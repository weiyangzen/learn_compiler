# Research: sources/llvm-project/libc/src/__support/threads/raw_mutex.h

## Purpose
Implements a small futex-backed timed lock for internal use, without ownership, robustness, or recursion semantics.

## Important APIs/Data Structures
`RawMutex` stores a `Futex` with states `UNLOCKED`, `LOCKED`, and `IN_CONTENTION`. Public methods include `try_lock`, `lock`, `unlock`, `destroy`, `get_raw_futex`, and `reset`.

## Control Flow
The fast path CASes `UNLOCKED` to `LOCKED`. The slow path spins briefly, optionally converts realtime timeouts to monotonic, marks contention with exchange, sleeps on the futex, and retries until acquired or timeout occurs. Unlock stores `UNLOCKED` and wakes one waiter if the prior state indicated contention.

## Dependencies
Depends on errno macros, optional, assertions, optimization macros, platform futex utilities, sleep hints, `AbsTimeout`, and optional monotonicity conversion.

## Integration Points
Used as the base for Unix mutexes, condition-variable wait barriers, waiting queues in rwlocks, and other internal synchronization paths.

## Risks
It does not track owners, so invalid unlock detection only catches unlocking an already-unlocked futex. Timeout precision excludes spin and queue time. Correctness relies on all waiters using the contention state consistently.

## Test/Build Signals
Tests should cover try-lock, contended lock/unlock, timed timeout, wake on contention, reset/destroy assertions, and private/shared futex selection through wrappers.
