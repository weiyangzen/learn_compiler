# Research: sources/linux/tools/testing/selftests/arm64/bti/syscall.S

## Purpose
This assembly file implements a small freestanding syscall wrapper for the BTI test runtime.

## Important APIs/Data Structures
It exports `syscall`, moves the syscall number from `w0` to `w8`, shifts up to six arguments into `x0`-`x5`, executes `svc #0`, and returns.

## Control Flow
C runtime helpers call `syscall(nr, ...)`; the wrapper maps arguments to the Linux arm64 syscall convention and returns the raw kernel result.

## Dependencies
It depends on `assembler.h` and arm64 syscall ABI conventions.

## Integration Points
`system.c` and `signal.c` use this wrapper for `exit`, `write`, `rt_sigaction`, and `rt_sigprocmask`.

## Risks
It does not set `errno` or handle errors like libc. Callers must interpret raw negative return values if needed.

## Test/Build Signals
If broken, the freestanding tests cannot print, install signal handlers, or exit normally.
