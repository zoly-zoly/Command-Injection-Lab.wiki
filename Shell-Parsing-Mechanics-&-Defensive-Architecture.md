# Command Injection Deep-Dive: Shell Parsing Mechanics & Defensive Architecture

Welcome to the official Wiki for the **Command Injection Masterclass Lab Suite**. This wiki is designed to be an advanced architectural reference guide, shifting the focus from "running a semicolon id command" to **how operating system shells parse metacharacters**, argument injection vectors, tokenization differences across shells (`sh`, `bash`, `dash`), and robust enterprise remediation strategies.

---

## 🔬 Part 1: How Operating System Shells Parse Input

OS Command Injection occurs when an application passes untrusted user input directly to a shell execution sink. Unlike simple string concatenation, understanding command injection requires understanding how shells (like Bourne Shell `sh`, Bourne-Again Shell `bash`, or Debian Almquist Shell `dash`) tokenize and execute commands.

```
[ Inbound Raw HTTP Request ]
            │
            ├─► 1. PHP Shell Sinks (`shell_exec`, `exec`, `system`, `popen`)
            │
            ├─► 2. Shell Metacharacter Tokenization (`;`, `&&`, `||`, `|`, `\n`, `` ` ``)
            │
            ├─► 3. Command Expansion (Brace expansion, variable substitution `${IFS}`)
            │
            └─► 4. Child Process Fork & Execution (`execve` syscall)
```

### Contextual Vulnerability Matrix

| Execution Sink | Vulnerable Pattern | Why Standard Sanitization Fails | Required Defense |
| :--- | :--- | :--- | :--- |
| **Direct Concatenation** | `shell_exec("ping -c 3 " . $ip)` | Raw semicolons and ampersands chain arbitrary commands. | Strict Whitelisting or Parameterized API |
| **Quoted Argument** | `shell_exec("traceroute \"$target\"")` | Double quotes allow closing quote injection (`" ; id #`). | `escapeshellarg()` + strict validation |
| **CLI Argument Flag** | `shell_exec("grep -r " . $arg . " /etc/passwd")` | `escapeshellarg()` prevents chaining, but allows flag injection (`-r`, `--include`). | Validate parameter prefix or use getopt |
| **Subshell Evaluation** | `shell_exec("echo " . $key)` | Backticks `` `...` `` or `$()` evaluate expressions even if spaces/semicolons are blocked. | Exact alphanumeric whitelisting |

---

## 🎯 Part 2: Advanced Attack Archetypes

### 1. Argument Flag Injection (`grep`, `tar`, `find`)
Even when developers correctly use `escapeshellarg()` to wrap user input in single quotes (preventing command chaining separators like `;` or `&&`), CLI utilities parse parameters starting with a hyphen (`-`) as flags.
*   **The Flaw:** `grep -r 'USER_INPUT' /etc/passwd` treats anything starting with `-` as a command-line flag rather than a search query.
*   **The Bypass:** Passing `--exclude` or other utility-specific flags alters the tool's execution flow or allows file read/write operations without executing arbitrary shell scripts.

### 2. Sandbox Escapes & Binary Blacklist Bypasses (Level 10)
When applications implement naive keyword blacklists (`cat`, `sh`, `bash`, `nc`), attackers use alternative binaries and environment expansion techniques.
*   **Alternative File Readers:** `more`, `less`, `head`, `tail`, `awk`, `sed`, `rev`, `dd`.
*   **Wildcard Expansion:** Reading files without typing their exact names using wildcards (e.g. `/???/c?? /???/p??sswd`).
*   **Alternative Shells:** Invoking `/usr/bin/python3`, `/usr/bin/perl`, or `/usr/bin/node` to execute system commands.

---

## 🛡️ Part 3: Defensive Architecture (The Industry Standard)

To eliminate Command Injection across an enterprise application, implement a **Defense-in-Depth Pipeline**:

```
                  ┌────────────────────────────────────────┐
                  │          Inbound Untrusted Input       │
                  └───────────────────┬────────────────────┘
                                      │
                                      ▼
                        [ Strict Whitelist Validation ]
                          (Regex: /^[0-9]{1,3}(\.[0-9]{1,3}){3}$/)
                                      │
                                      ▼
                         [ Avoid Shell Sinks Entirely ]
                       (Use native language socket/API libraries)
                                      │
                                      ▼
                       [ If Shell Unavoidable: escapeshellarg() ]
                                      │
                                      ▼
                         [ Isolated Container Sandbox ]
                        (Docker / Least-Privilege User)
```

### 1. Avoid Shell Sinks Entirely
Never use `shell_exec`, `exec`, `system`, `passthru`, or `popen` when native libraries exist. For example, use PHP's native socket functions or cURL library instead of shelling out to `ping` or `nslookup`.

### 2. Strict Whitelist Regular Expressions
If user input represents an IP address, domain, or identifier, validate it against a rigid regex before processing:
```php
if (!filter_var($ip, FILTER_VALIDATE_IP)) {
    die("Invalid IP address format.");
}
```

---
*Documentation curated by **Zoly** for the advancement of secure application architecture.*