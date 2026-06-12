# Research: sources/linux/tools/testing/selftests/arm64/bti/signal.c

## Purpose
This file implements minimal signal-set and signal-action wrappers for the freestanding BTI test binary.

## Important APIs/Data Structures
It implements `sigemptyset()`, `sigaddset()`, `sigaction()`, and `sigprocmask()` using Linux signal structures and raw syscall wrappers.

## Control Flow
The set helpers mutate `sigset_t` bit arrays directly. `sigaction()` and `sigprocmask()` call `__NR_rt_sigaction` and `__NR_rt_sigprocmask` through the local `syscall()` wrapper.

## Dependencies
It depends on `system.h`, `signal.h`, Linux signal layout, and the syscall wrapper from `syscall.S`.

## Integration Points
`test.c` uses these helpers to install a SIGILL handler and unblock SIGILL in the freestanding runtime.

## Risks
The implementation assumes kernel signal-set sizing and bit layout. It is deliberately minimal and not a full libc-compatible signal implementation.

## Test/Build Signals
Runtime failure to install or unblock SIGILL would break BTI exception handling and likely cause process termination instead of TAP results.
