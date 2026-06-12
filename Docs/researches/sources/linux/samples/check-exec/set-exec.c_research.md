# Research: sources/linux/samples/check-exec/set-exec.c

## Purpose
- Wrapper utility that sets check-exec securebits for file restriction and/or interactive denial, locks them, and then executes a requested command.

## Important APIs/Data Structures
- `print_usage()` documents `-f` for `SECBIT_EXEC_RESTRICT_FILE` and `-i` for `SECBIT_EXEC_DENY_INTERACTIVE`.
- `prctl(PR_GET_SECUREBITS)` reads current securebits; `prctl(PR_SET_SECUREBITS, ...)` applies and locks requested bits.
- `execvpe()` executes the target command with the inherited environment.

## Control Flow
- `main()` parses `-f`/`-i`, validates that at least one policy and a command are present, computes locked securebits, applies them if needed, and execs the command.
- If securebit setting or exec fails, it prints diagnostics and exits non-zero.

## Dependencies
- Depends on Linux securebit constants and `prctl()` support for the check-exec feature.
- Uses GNU `execvpe()` and generated UAPI headers through the sample Makefile.

## Integration Points
- Built as `set-exec` and used to run `inc` or scripts under check-exec policy.
- Complements `inc.c`, which reads the same securebits to decide whether to allow interpretation.

## Risks
- On kernels without these securebits, setting policy fails and the sample cannot demonstrate behavior.
- Locked bits are inherited by the executed process tree, so the wrapper intentionally cannot relax policy afterward.

## Test/Build Signals
- Success prints `Executing command...` and then the target process takes over.
- Failure prints a securebit support hint or an `exec` error and exits non-zero.
