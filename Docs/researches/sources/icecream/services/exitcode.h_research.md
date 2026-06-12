# Research: sources/icecream/services/exitcode.h

## Purpose
`exitcode.h` centralizes Icecream/distcc-style process exit codes and declares the helper that maps child wait status to user-visible return codes.

## Important APIs/Data Structures
- `enum dcc_exitcode` reserves values `100` through `119` for transport, compiler, recursion, access, and test-socket failures.
- `shell_exit_status(int status)` exposes the wait-status conversion helper implemented in `exitcode.cpp`.

## Control Flow
- This header has no runtime flow, but it defines the symbolic exit values other modules return from temp-file creation, CPU detection, and subprocess helpers.

## Dependencies
- None beyond the consumer including it.

## Integration Points
- `ncpus.c` and `tempfile.c` return values from `dcc_exitcode`.
- `util.cpp` uses `shell_exit_status()`.
- The constants provide a shared vocabulary for failure reporting across service helpers.

## Risks
- Exit codes must remain in the shell-safe `1..255` range noted in the comments.
- Reusing or renumbering values can break scripting expectations around daemon and compiler wrapper failures.

## Test/Build Signals
- Build success depends on all users compiling against the same enum definition.
- The presence of `EXIT_TEST_SOCKET_ERROR` indicates at least some test harness code outside the listed subset keys off these values.
