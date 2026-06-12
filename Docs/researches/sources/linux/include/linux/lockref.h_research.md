# Research: sources/linux/include/linux/lockref.h

## Purpose
Defines a combined spinlock/reference-count primitive where reference count updates are atomic with respect to the associated lock.

## Important APIs/Data Structures
`struct lockref` contains either a combined `aligned_u64 lock_count` for `USE_CMPXCHG_LOCKREF` architectures or a `spinlock_t lock` plus `int count`. APIs include `lockref_init`, `lockref_get`, `lockref_put_return`, `lockref_get_not_zero`, `lockref_put_or_lock`, `lockref_mark_dead`, `lockref_get_not_dead`, and `__lockref_is_dead`.

## Control Flow
Initialization sets up the lock and starts count at 1. Fast paths may use cmpxchg over lock and count when supported; otherwise external implementation can take the spinlock. `lockref_put_or_lock` conditionally returns with the lock acquired.

## Dependencies
Includes spinlock definitions and generated bounds for `SPINLOCK_SIZE`.

## Integration Points
Used by reference-counted objects that need safe transition to locked slow paths, such as cache entries or dentries. The `__cond_acquires` annotation informs static analysis about conditional lock acquisition.

## Risks
`__lockref_is_dead` requires the spinlock for reliable results. Combined cmpxchg availability depends on architecture, SMP, and spinlock size constraints.

## Test/Build Signals
Build coverage should include architectures with and without `CONFIG_ARCH_USE_CMPXCHG_LOCKREF`. Runtime tests should cover get/put races, dead marking, and put-or-lock ownership.
