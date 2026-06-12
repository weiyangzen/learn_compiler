# Research: sources/icecream/services/exitcode.cpp

## Purpose
`exitcode.cpp` converts `waitpid()` status words into shell-style process exit codes so Icecream can report child compiler results consistently.

## Important APIs/Data Structures
- `shell_exit_status(int status)` is the only exported function.
- It uses `WIFEXITED`, `WEXITSTATUS`, `WIFSIGNALED`, and `WTERMSIG` from `<sys/wait.h>`.

## Control Flow
- If the child exited normally, the function returns the exact child exit code.
- If the child died from a signal, it returns `signal + 128`, matching common shell behavior.
- Otherwise it returns `-1` for indeterminate states.

## Dependencies
- `exitcode.h` for declaration.
- POSIX wait macros from `<sys/wait.h>`.

## Integration Points
- `util.cpp` uses this helper after `waitpid()` in `read_command_output()`.
- Any service code that proxies compiler subprocess status can reuse this normalization.

## Risks
- The fallback `-1` is outside the normal shell exit range, so callers must handle it explicitly.
- Semantics are Unix-specific; non-POSIX platforms would need equivalent wait-status behavior.

## Test/Build Signals
- The file is tiny and deterministic; the main signal is successful linking anywhere `shell_exit_status()` is used.
- No dedicated test file in the listed subset targets it directly.
