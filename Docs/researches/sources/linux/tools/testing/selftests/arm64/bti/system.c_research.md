# Research: sources/linux/tools/testing/selftests/arm64/bti/system.c

## Purpose
This file provides minimal process-exit and write helpers for the freestanding BTI test runtime.

## Important APIs/Data Structures
It implements `exit(int)` using `__NR_exit` and `write(int, const void *, size_t)` using `__NR_write`, both through the local `syscall()` wrapper.

## Control Flow
`exit()` performs the raw exit syscall and marks the following path unreachable. `write()` forwards arguments and returns the raw syscall result.

## Dependencies
It depends on `system.h`, `asm/unistd.h`, and `syscall.S`.

## Integration Points
`test.c` uses `write()` for TAP output and `exit()` for final status or unexpected SIGILL handling.

## Risks
No libc buffering or errno handling is available. All output formatting in `test.c` must work with raw writes.

## Test/Build Signals
Runtime TAP output and process exit status validate these helpers indirectly.
