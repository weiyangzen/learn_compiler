# Research: sources/linux/tools/perf/util/rwsem.c

## Purpose
`rwsem.c` implements perf's userspace read-write semaphore wrapper. It maps read/write lock operations to `pthread_rwlock_t` by default, or to an error-checking mutex when `RWS_ERRORCHECK` is enabled.

## Important APIs/data structures
The public functions are `init_rwsem`, `exit_rwsem`, `down_read`, `up_read`, `down_write`, and `up_write`. They operate on `struct rw_semaphore` from `rwsem.h`.

## Control flow
Initialization and teardown create or destroy the underlying lock. In normal builds, read locks call `pthread_rwlock_rdlock`, write locks call `pthread_rwlock_wrlock`, and unlock calls `pthread_rwlock_unlock`. When global `perf_singlethreaded` is true, lock/unlock operations return success without touching pthread state. Error-check mode uses a single mutex for both read and write paths.

## Dependencies
The file depends on `util.h` for `perf_singlethreaded`, `rwsem.h`, pthread rwlocks, and optionally `mutex.h`. Thread-safety analysis annotations are applied in the header and implementation.

## Integration points
This wrapper lets perf code use kernel-like `down_read`/`up_read` and `down_write`/`up_write` naming in userspace while allowing single-threaded fast paths.

## Risks
Skipping locks when `perf_singlethreaded` is set requires that the global mode be accurate. Error-check mode changes rwlock semantics to a mutex, removing reader concurrency. Return values are passed through but many callers may ignore them.

## Test/build signals
Signals include pthread-enabled builds, lock/unlock success in single- and multi-thread modes, writer exclusion, reader concurrency in normal mode, and optional error-check builds.
