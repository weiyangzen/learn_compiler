# Research: sources/linux/scripts/checker-valid.sh

## Purpose

`checker-valid.sh` tests whether a static-analysis checker command exists and can process a small C snippet without reporting errors.

## Important APIs and Data Structures

- The checker command is passed as `$@`; `$1` is checked with `command -v`.
- `mktemp` creates a temporary C file removed by a trap.
- The test snippet uses `__typeof_unqual__` to validate checker language support.
- Output is reduced to `1` for no error lines and `0` when stderr/stdout contains `error`.

## Control Flow

The script exits one if the checker executable is unavailable. It writes the test C file, runs the checker command on it, pipes combined output to `awk`, and prints whether no line matched `error`. The shell uses `-e -u`, so setup failures are fatal.

## Dependencies

It depends on POSIX shell, `mktemp`, `awk`, and the target checker, commonly Sparse. The checker must accept a file path argument.

## Integration Points

kbuild can use this as a capability probe before enabling checker-based analysis. It works around checkers that may return success even when they print parse errors.

## Risks

The result is printed rather than used as the shell exit status of the `awk` boolean, so callers must consume stdout correctly. Matching the substring `error` can catch unrelated text or miss differently worded failures. `$1` only validates the first command word for wrapper commands.

## Test and Build Signals

Signals include output `1` for a checker that supports the snippet, output `0` when the checker reports an error, and exit one when the executable cannot be found.
