# Research: sources/linux/tools/testing/selftests/net/lib/ksft.h

## Purpose
`ksft.h` provides tiny C helpers for synchronization between C selftest helpers and Python/shell kselftest harnesses. It lets a child process signal readiness and wait for a parent-controlled termination event.

## Important APIs/Data Structures
- `ksft_ready()` writes `"ready\n"` to `KSFT_READY_FD` when present, otherwise to stdout.
- `ksft_wait()` reads one byte from `KSFT_WAIT_FD` when present, otherwise stdin.
- Both helpers parse file descriptor numbers from environment variables and close non-standard descriptors after use.

## Control Flow
A long-running helper calls `ksft_ready()` after initialization, then `ksft_wait()` before exiting. The parent harness passes pipe file descriptors through the environment and uses them to coordinate startup and shutdown.

## Dependencies
The header depends only on libc/POSIX calls: `getenv`, `atoi`, `write`, `read`, `close`, and `perror`.

## Integration Points
`xdp_helper.c` includes this header. Python `lib/py/utils.py` has matching `cmd`/`bkg` support for `KSFT_READY_FD` and `KSFT_WAIT_FD`.

## Risks
Invalid descriptor strings are reported but do not abort. `sizeof("ready\n" array)` writes the trailing NUL as well as the text, so consumers should treat any nonempty read as readiness rather than exact text. Blocking reads can hang if the parent does not signal.

## Test/Build Signals
Compilation of helpers including this header is the build signal. Runtime success is visible when a parent using `ksft_wait` receives readiness and can terminate the child cleanly.
