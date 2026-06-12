# Research: sources/linux/tools/testing/selftests/futex/include/futextest.h

## Purpose
Provides glibc-independent futex syscall wrappers and atomic futex helpers for functional tests.

## Important APIs/Data Structures
Defines `futex_t`, futex op fallback constants, time64 `SYS_futex` compatibility, macro `futex()`, and wrappers for wait, wake, bitset, PI lock/unlock, wake-op, requeue, cmp-requeue, wait-requeue-PI, cmp-requeue-PI, and atomic futex operations.

## Control Flow
All futex operation helpers call the raw `SYS_futex` syscall with the requested op and flags.

## Dependencies
Requires Linux futex UAPI and syscall headers; handles libc/kernel-header gaps for time64 and newer futex op codes.

## Integration Points
Core include used by nearly every futex functional test.

## Risks
Macro argument overloading mirrors futex syscall quirks and can be misused. Time64 selection is architecture-sensitive.

## Test/Build Signals
Build failures indicate UAPI/syscall mismatch; runtime signals are errno and return values checked by individual tests.
