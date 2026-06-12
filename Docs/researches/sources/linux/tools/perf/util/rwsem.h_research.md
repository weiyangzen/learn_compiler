# Research: sources/linux/tools/perf/util/rwsem.h

## Purpose
`rwsem.h` declares perf's userspace read-write semaphore abstraction and lock annotations.

## Important APIs/data structures
`struct rw_semaphore` contains either `struct mutex mtx` when `RWS_ERRORCHECK` is nonzero or `pthread_rwlock_t lock` otherwise. It declares initialization, teardown, read lock/unlock, and write lock/unlock functions. Annotation macros such as `LOCKABLE`, `SHARED_LOCK_FUNCTION`, and `EXCLUSIVE_LOCK_FUNCTION` document locking behavior for static analysis.

## Control flow
Users initialize a semaphore, take read or write locks around protected regions, release them, then destroy the semaphore. The actual behavior is implemented in `rwsem.c`.

## Dependencies
The header depends on pthreads and `mutex.h` for annotations and optional mutex backing.

## Integration points
Perf code can include this header to use kernel-like rwsem naming while compiling in userspace with pthreads.

## Risks
Changing `RWS_ERRORCHECK` alters the layout and concurrency semantics of `struct rw_semaphore`. Objects must not be copied after initialization. Callers must pair read/write operations correctly despite identical unlock implementation in normal mode.

## Test/build signals
Builds should validate pthread availability and thread-safety annotations. Runtime checks should exercise read and write paths and teardown after lock use.
