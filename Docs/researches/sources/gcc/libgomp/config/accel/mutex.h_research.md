# Research: sources/gcc/libgomp/config/accel/mutex.h

## Purpose
This header defines the accelerator-private mutex abstraction used by generic libgomp code on NVPTX-style targets.

## Important APIs/Data Structures
`gomp_mutex_t` is an `int`, `GOMP_MUTEX_INIT_0` advertises zero-initializability, and the API is the inline set `gomp_mutex_init`, `gomp_mutex_destroy`, `gomp_mutex_lock`, and `gomp_mutex_unlock`.

## Control Flow
Locking spins on `__sync_lock_test_and_set` until it acquires a `1` state, and unlocking uses `__sync_lock_release`. Initialization just writes zero; destroy is a no-op.

## Dependencies
It depends only on GCC atomic builtins and the private mutex contract expected by generic sources such as `atomic.c` and `lock.c`.

## Integration Points
This header is the synchronization backend under accelerator `lock.c`, barrier helpers, semaphores, and any other generic libgomp component compiled for the accelerator target.

## Risks
The implementation is pure busy-wait with no fairness or backoff, so it can be expensive under heavy contention. Because it is header-only, any ABI or semantic change propagates everywhere at compile time.

## Test/Build Signals
Signals include successful compilation of all accelerator synchronization users and correct mutual exclusion in lock-heavy runtime paths.
