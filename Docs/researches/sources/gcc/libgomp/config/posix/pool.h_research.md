# Research: sources/gcc/libgomp/config/posix/pool.h

## Purpose
Defines the default POSIX thread-pool acquisition and release helpers for libgomp.

## Important APIs/Data Structures
- `gomp_get_thread_pool(struct gomp_thread *thr, unsigned nthreads)`.
- `gomp_release_thread_pool(struct gomp_thread_pool *pool)`.
- `gomp_adjust_thread_attr(pthread_attr_t *attr, pthread_attr_t *mutable_attr)`.

## Control Flow
- `gomp_get_thread_pool` lazily allocates a `gomp_thread_pool`, initializes bookkeeping fields, sets `threads_busy`, and stores the thread object in thread-local storage via `pthread_setspecific`.
- `gomp_release_thread_pool` and `gomp_adjust_thread_attr` are intentional no-ops in the default implementation.

## Dependencies
- Includes `libgomp.h`.
- Uses `gomp_malloc` and pthread TLS APIs.

## Integration Points
- Called by generic team-management code when host threads need a pool.
- Serves as the baseline overridden by more specialized targets like RTEMS.

## Risks
- The default implementation never reuses or returns pools to a reservoir, so resource management is intentionally simple rather than optimal.
- Failure in `pthread_setspecific` is unchecked.

## Test/Build Signals
- Build signal is successful pthread/TLS compilation.
- Runtime signal is stable thread-pool reuse across repeated parallel regions.
