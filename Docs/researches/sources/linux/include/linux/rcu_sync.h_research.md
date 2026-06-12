# Research: sources/linux/include/linux/rcu_sync.h

## Purpose
This header defines `rcu_sync`, infrastructure for coordinating lightweight reader fast paths with updater periods that require RCU grace-period synchronization.

## Important APIs/data structures
`struct rcu_sync` contains `gp_state`, `gp_count`, a wait queue, and an RCU callback head. `rcu_sync_is_idle()` checks whether readers may use fast paths and asserts it is called inside an RCU read-side critical section. APIs are `rcu_sync_init()`, `rcu_sync_enter()`, `rcu_sync_exit()`, and `rcu_sync_dtor()`. `DEFINE_RCU_SYNC()` provides static initialization.

## Control flow
Users initialize a sync object. Readers check `rcu_sync_is_idle()` inside RCU read-side sections to decide whether fast paths are permitted. Updaters enter and exit synchronization periods, with implementation code managing grace periods and waiters.

## Dependencies
It includes wait queues and `rcupdate.h`, and uses `struct rcu_head`, lockdep RCU assertions, and wait queue initialization macros.

## Integration points
Subsystems that need occasional updater exclusion without imposing heavy reader locking can use this as an RCU-mediated reader/writer coordination primitive.

## Risks
`rcu_sync_is_idle()` must be called under an RCU read lock; otherwise lockdep warns and readers may observe stale state. Users must pair enter/exit calls and destroy only after no outstanding synchronization.

## Test/build signals
Signals include lockdep-clean reader checks, updater enter/exit nesting or count behavior, grace-period waiting under contention, static initializer builds, and teardown after all callbacks complete.
