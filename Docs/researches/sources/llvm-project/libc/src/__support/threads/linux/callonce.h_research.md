# Research: sources/llvm-project/libc/src/__support/threads/linux/callonce.h

## Purpose
Provides the Linux futex-backed call-once implementation.

## Important APIs/Data Structures
`CallOnceFlag` is an alias for `Futex`. State constants are `NOT_CALLED`, `START`, `WAITING`, and `FINISH`. Functions are `callonce_fastpath()` and templated `callonce_slowpath()`.

## Control Flow
The fast path reads for `FINISH`. In the slow path, the first caller CASes `NOT_CALLED` to `START`, runs the callback, stores `FINISH`, and wakes all waiters if needed. Racing callers transition `START` to `WAITING` or observe `WAITING`, then futex-wait until completion.

## Dependencies
Depends on Linux futex utilities and libc config macros.

## Integration Points
Included by generic `threads/callonce.h` and used by one-time initialization code.

## Risks
If the callback throws or otherwise fails to return normally, the flag can remain in a non-finished state. Memory-ordering defaults from `Futex` operations must publish callback side effects to waiters.

## Test/Build Signals
Tests should run many concurrent callers, force waiters into the futex path, verify exactly one callback execution, and verify later calls hit the fast path.
