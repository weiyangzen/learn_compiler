# Research: sources/linux/kernel/locking/spinlock_rt.c

## Purpose
Implements PREEMPT_RT substitutions for spinlocks and rwlocks using rtmutex-backed sleeping locks while preserving key spinlock semantics such as migration disabling and RCU read-side coverage.

## Important APIs/Data Structures
- Defines `RT_MUTEX_BUILD_SPINLOCKS` and includes `rtmutex.c`.
- Exports `rt_spin_lock()`, nested variants, `rt_spin_unlock()`, `rt_spin_lock_unlock()`, `rt_spin_trylock()`, `rt_spin_trylock_bh()`, `__rt_spin_lock_init()`, RT read/write lock APIs, and `__rt_rwlock_init()`.
- Uses `spinlock_t::lock` as an `rt_mutex_base` and `rwlock_t::rwbase` as `struct rwbase_rt`.
- Includes `rwbase_rt.c` with RT-lock-specific adapter macros.

## Control Flow
- RT spin lock acquisition annotates lockdep, may sleep through `rtlock_slowlock()`, then enters RCU read-side state and disables migration.
- Unlock releases lockdep, enables migration, exits RCU read-side state, then clears the underlying rtmutex or calls slow unlock.
- Trylock acquires the rtmutex only if immediately possible and applies lockdep/RCU/migration state on success.
- RT rwlock read/write operations use `rwbase_rt.c`, then establish RCU/migration state around the held critical section.
- BH trylock disables bottom halves before attempting and restores them on failure.

## Dependencies
- Depends on rtmutex core, rwbase RT common code, public spinlock/rwlock structures, RCU preempt state, migration control, lockdep, scheduler RT-lock wait state helpers, and exports.
- Only relevant for PREEMPT_RT builds.

## Integration Points
- Replaces normal spinlock/rwlock APIs in RT kernels where many spinlocks become sleepable.
- Lockdep uses wait-config classes rather than raw spin classes for these substituted locks.
- RCU and migration control preserve assumptions made by code that expects non-RT spinlocks to disable preemption.

## Risks
- Code holding an RT spinlock can sleep; raw spinlocks are still needed for truly atomic contexts.
- Ordering of `migrate_enable()` and `rcu_read_unlock()` differs between spin and write unlock paths and must match RT locking semantics.
- State-preserving RT lock waits are required so normal wakeups are not lost while blocked on a substituted spinlock.
- Inclusion of `rtmutex.c` and `rwbase_rt.c` makes macro setup and symbol scope fragile.

## Test/Build Signals
- Build with `CONFIG_PREEMPT_RT`, `CONFIG_DEBUG_LOCK_ALLOC`, and RT rwlock support.
- Run RT latency, lockdep, RCU, migration, and spin/rwlock contention tests.
- Validate that raw atomic-context users still use raw spinlocks and that substituted locks do not trigger sleeping-in-atomic warnings.
