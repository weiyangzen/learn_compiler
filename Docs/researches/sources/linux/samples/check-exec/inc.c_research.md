# Research: sources/linux/samples/check-exec/inc.c

## Purpose
- Tiny script interpreter sample used to demonstrate executable-file and interactive-execution checks with new securebits and `execveat(..., AT_EXECVE_CHECK)`.

## Important APIs/Data Structures
- `sys_execveat()` wraps the raw `execveat` syscall with custom flags.
- `interpret_buffer()` parses one-character commands: `?` reads a number, `+` increments/prints it, and `#` comments are ignored.
- `interpret_stream()` calls `execveat` with `AT_EMPTY_PATH | AT_EXECVE_CHECK` on the script fd before reading/interpreting it.
- `main()` reads securebits `SECBIT_EXEC_DENY_INTERACTIVE` and `SECBIT_EXEC_RESTRICT_FILE`, parses `-c` and `-i`, and chooses command, stdin, or file interpretation.

## Control Flow
- The program first reads current securebits to determine whether interactive or file script interpretation should be restricted.
- `-c` interprets an inline command string unless interactive interpretation is denied.
- `-i` interprets stdin through `interpret_stream()` and restricts it based on interactive-deny policy.
- A script filename is opened and checked through `AT_EXECVE_CHECK`, restricted according to file-execution policy, then interpreted.

## Dependencies
- Depends on Linux `prctl(PR_GET_SECUREBITS)`, securebit constants, and `execveat` with `AT_EXECVE_CHECK`.
- Uses generated UAPI headers made available by the sample Makefile.

## Integration Points
- Built as `inc` by `samples/check-exec/Makefile` and used by the `.inc` scripts' shebang lines.
- Pairs with `set-exec.c`, which sets securebits before executing this interpreter.
- Referenced by kernel selftests and documentation for the check-exec userspace API.

## Risks
- Kernel support for the securebits and `AT_EXECVE_CHECK` is required; older kernels will fail or ignore the intended policy.
- The interpreter reads at most 127 script bytes into a fixed buffer, adequate for samples but not general scripts.
- Inline command parsing treats any non-comment line longer than one character as an error.

## Test/Build Signals
- Normal script execution prints incremented numbers.
- Policy denial prints `ERROR: Interactive interpretation denied.` or `ERROR: Script execution check` and exits non-zero.
- Build signal is successful compilation of the `inc` user program.
