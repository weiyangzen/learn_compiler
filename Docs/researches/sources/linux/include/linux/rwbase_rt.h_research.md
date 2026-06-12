# Research: sources/linux/include/linux/rwbase_rt.h

## Purpose
This header defines the shared PREEMPT_RT reader/writer base primitive used by RT rwlocks and RT rwsems.

## Important APIs/Data Structures
`struct rwbase_rt` contains an atomic reader state and an embedded `rt_mutex_base`. `READER_BIAS` and `WRITER_BIAS` encode unlocked/read/write states. APIs are `__RWBASE_INITIALIZER`, `init_rwbase_rt()`, `rw_base_is_locked()`, `rw_base_is_write_locked()`, and `rw_base_is_contended()`.

## Control Flow
RT lock types initialize the base with reader bias and an rtmutex. Lock and unlock implementations outside this header adjust the atomic reader counter and use the rtmutex base for blocking/writer serialization.

## Dependencies
The header depends on `linux/rtmutex.h` and atomics. It is included by RT variants of rwlock and rwsem type headers.

## Integration Points
`rwlock_types.h`, `rwlock_rt.h`, and `rwsem.h` use this type when `CONFIG_PREEMPT_RT` is enabled. It provides common state queries for lock assertions and contention checks.

## Risks
The bias constants are part of the lock encoding; changing them without matching implementation code would break state interpretation. `rw_base_is_contended()` is a heuristic over atomic state, not a waiter-list inspection.

## Test/Build Signals
Build PREEMPT_RT configurations. Runtime validation should include read lock concurrency, writer exclusion, state assertions, and contention reporting through RT rwlock/rwsem users.
