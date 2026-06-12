# Research: sources/gcc/libgomp/config/linux/mutex.h

## Purpose
Defines libgomp's Linux private mutex as a single atomic integer and provides the uncontended fast path inline.

## Important APIs/Data Structures
- `typedef int gomp_mutex_t;`
- `GOMP_MUTEX_INIT_0` is `1`, signaling that static zero-initialization is not the ready state.
- Inline APIs: `gomp_mutex_init`, `gomp_mutex_destroy`, `gomp_mutex_lock`, `gomp_mutex_unlock`.
- External slow paths: `gomp_mutex_lock_slow`, `gomp_mutex_unlock_slow`.

## Control Flow
- `gomp_mutex_init` stores `0` for unlocked.
- `gomp_mutex_lock` CASes `0 -> 1`; failure dispatches to `gomp_mutex_lock_slow` with the observed value.
- `gomp_mutex_unlock` exchanges `0`; if the previous value was negative, it calls `gomp_mutex_unlock_slow` to wake a waiter.

## Dependencies
- Uses GCC atomic builtins and libgomp memory-model macros.
- Expects `gomp_mutex_lock_slow` and `gomp_mutex_unlock_slow` from `mutex.c`.

## Integration Points
- Included by Linux barrier, semaphore, and task-management code that needs internal mutual exclusion.
- The integer layout influences generated public lock sizes indirectly through Linux `omp-lock.h`.

## Risks
- State encoding is compact but non-obvious; callers must never bypass these helpers.
- `GOMP_MUTEX_INIT_0 == 1` means code that relies on raw zero-filled storage without explicit init would be wrong.

## Test/Build Signals
- Header-only fast path should compile on all Linux libgomp targets with atomic builtins enabled.
- Contention tests exercise the transition into `mutex.c` slow paths.
