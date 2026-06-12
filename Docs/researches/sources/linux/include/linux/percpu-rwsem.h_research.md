# Research: sources/linux/include/linux/percpu-rwsem.h

## Purpose
Declares per-CPU reader/writer semaphores optimized for frequent readers and infrequent writers by counting readers per CPU and coordinating writers through RCU synchronization.

## Important APIs/Data Structures
`struct percpu_rw_semaphore` contains `rcu_sync rss`, per-CPU `read_count`, writer wait state, waiter queue, writer block atomic, and optional lockdep map. Macros define static semaphores with per-CPU read-count storage. Public APIs include `percpu_down_read()`, `percpu_down_read_freezable()`, `percpu_down_read_trylock()`, `percpu_up_read()`, `percpu_down_write()`, `percpu_up_write()`, init/free helpers, lockdep assertions, and cleanup-guard definitions.

## Control Flow
Readers take the fast path when `rcu_sync_is_idle()` is true: disable preemption, increment the local read count, and reenable preemption. When a writer is active or pending, readers call `__percpu_down_read()` for the slow path and memory barriers. Reader unlock decrements the local counter and wakes the writer in slow mode. Writers are implemented externally and coordinate by blocking new fast readers and waiting for per-CPU counts to drain.

## Dependencies
Depends on per-CPU allocation/access, `rcu_sync`, `rcuwait`, wait queues, atomics, lockdep, and cleanup guards.

## Integration Points
Used by core subsystems that need cheap read-side exclusion with rare global updates. The guard macros integrate with scoped cleanup patterns.

## Risks
Memory ordering comments mark critical barriers; weakening them can let writers miss reader critical sections. Readers must pair every successful down with up. Freeing requires `percpu_free_rwsem()` for dynamically initialized semaphores.

## Test/Build Signals
Lockdep builds validate acquisition tracking. Concurrency tests should stress fast readers, slow readers under writer pressure, trylock failure/success, freezable read locks, and writer wakeups.
