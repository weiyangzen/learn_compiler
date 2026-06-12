# Research: sources/linux/tools/include/linux/rwsem.h

## Purpose

`rwsem.h` maps Linux read/write semaphore names onto POSIX pthread read/write locks for tools builds. It gives kernel-derived code a familiar API for shared/exclusive locking in user space.

## Important APIs/Data Structures

`struct rw_semaphore` contains a `pthread_rwlock_t lock`. The inline API includes `init_rwsem()`, `exit_rwsem()`, `down_read()`, `up_read()`, `down_write()`, and `up_write()`. `down_read_nested()` and `down_write_nested()` ignore lockdep subclass arguments and call the normal lock functions.

## Control Flow

Initialization creates the pthread rwlock. Read and write acquisition delegate to `pthread_rwlock_rdlock()` and `pthread_rwlock_wrlock()`. Both release paths call `pthread_rwlock_unlock()`. Destruction delegates to `pthread_rwlock_destroy()`.

## Dependencies

The file includes `<pthread.h>` and requires linking tools that use these APIs with pthread support when needed.

## Integration Points

It integrates Linux code that expects `struct rw_semaphore` with host-side tools, particularly shared caches, maps, or registries that need concurrent readers and exclusive writers.

## Risks

Pthread rwlocks do not model all kernel rwsem semantics, lockdep checks, interrupt state, or nested subclass tracking. Fairness and writer starvation behavior are implementation-defined by the host pthread library.

## Test/Build Signals

Signals include successful pthread compilation/linking and concurrency tests with multiple readers, writer exclusion, initialization/destruction paths, and error propagation from pthread calls when locks are misused.
