# Research: sources/linux/kernel/rcu/srcutiny.c

## Purpose
`srcutiny.c` implements the tiny SRCU backend for non-preemptible single-CPU use. It provides initialization, cleanup, read unlock, callback queuing, synchronous grace-period waits, and polling APIs for `struct srcu_struct` using simple counters, a work item, and an irq-work deferral path.

## Important APIs/Data Structures
- `init_srcu_struct_fields()` initializes the two nesting counters, wait queue, callback list head/tail, grace-period state flags, index counters, work item, list entry, and irq-work item in a `struct srcu_struct`.
- `init_srcu_struct()` or `__init_srcu_struct()` exposes SRCU initialization depending on `CONFIG_DEBUG_LOCK_ALLOC`.
- `cleanup_srcu_struct()` verifies there are no readers, pending callbacks, running grace periods, or index mismatches before teardown.
- `__srcu_read_unlock()` decrements the selected nesting counter and wakes a grace-period waiter when the counter reaches zero.
- `srcu_drive_gp()` is the workqueue grace-period engine. It removes queued callbacks, flips SRCU index state, waits for old-index readers to drain, invokes callbacks, and reschedules itself if more callbacks remain.
- `call_srcu()`, `synchronize_srcu()`, `get_state_synchronize_srcu()`, `start_poll_synchronize_srcu()`, and `poll_state_synchronize_srcu()` provide the exported update-side API surface.
- `srcu_boot_list` and `srcu_init_done` hold early boot callbacks until workqueues are ready.

## Control Flow
Initialization zeroes both reader nesting counters, prepares the wait queue and callback list, marks no grace period running or waiting, sets `srcu_idx` and `srcu_idx_max` to zero, and wires `srcu_work` to `srcu_drive_gp()` plus `srcu_irq_work` to `srcu_tiny_irq_work()`.

`call_srcu()` appends a callback to the per-`srcu_struct` callback list with interrupts saved, computes or updates the target grace-period cookie through `srcu_gp_start_if_needed()`, and either queues irq-work for normal operation or links the structure onto `srcu_boot_list` before SRCU init completes.

`srcu_drive_gp()` exits if another GP is running or no requested cookie is pending. Otherwise it marks the GP running, detaches the current callback list, chooses the old reader index from `srcu_idx`, advances the index into a waiting state, and waits on `srcu_wq` until the old nesting counter reaches zero. It then clears waiting state, advances the index again to complete the GP, invokes detached callbacks under BH disable/enable, clears `srcu_gp_running`, and schedules another work item if `srcu_idx` has not caught up to `srcu_idx_max`.

`synchronize_srcu()` performs lockdep checks, returns immediately before scheduler activation, then queues a stack `rcu_synchronize` callback and waits on its completion. Polling users obtain a future completion cookie with `get_state_synchronize_srcu()` or start a GP with `start_poll_synchronize_srcu()`, then check completion with `poll_state_synchronize_srcu()`.

## Dependencies
- SRCU public types and helpers from `linux/srcu.h`, including `struct srcu_struct`.
- RCU callback/completion helpers from `linux/rcupdate_wait.h`, plus `wakeme_after_rcu`.
- Workqueue, irq-work, wait queue, preemption, scheduler, delay, export, and mutex/lockdep infrastructure.
- Private RCU headers `"rcu.h"` and `"rcu_segcblist.h"`, plus `linux/rcu_node_tree.h`.
- `CONFIG_TREE_RCU` controls whether `rcu_scheduler_active` is defined locally or imported; `CONFIG_DEBUG_LOCK_ALLOC` controls lockdep-aware init.

## Integration Points
- Exports the tiny SRCU API with `EXPORT_SYMBOL_GPL()` for SRCU users and other kernel code.
- `srcu_init()` is called during boot to mark initialization complete and schedule any `srcu_struct` instances queued on `srcu_boot_list`.
- `srcu_tiny_irq_work()` defers `schedule_work()` out of contexts that might hold scheduler locks.
- The implementation relies on the broader SRCU read-lock side to increment the same `srcu_lock_nesting[]` counters that `__srcu_read_unlock()` decrements.

## Risks
- This backend assumes tiny, non-preemptible, single-CPU constraints. It deliberately uses minimal synchronization that would not be sufficient for a general SMP SRCU implementation.
- Grace-period progress depends on workqueue execution. Early boot callbacks are delayed until `srcu_init()` schedules them.
- `__srcu_read_unlock()` can wake waiters only from task context with interrupts enabled, so `srcu_drive_gp()` also polls with a timeout to avoid deadlock.
- Cleanup emits warnings if users destroy an SRCU domain with active readers, pending callbacks, a running GP, or inconsistent index state.
- Cookie comparison uses wrap-aware unsigned comparisons; incorrect manipulation of `srcu_idx` or `srcu_idx_max` would break polling and callback ordering.

## Test/Build Signals
- Build coverage depends on tiny SRCU configuration and the presence or absence of `CONFIG_TREE_RCU` and `CONFIG_DEBUG_LOCK_ALLOC`.
- Runtime correctness is signaled by lack of `WARN_ON()` reports in `cleanup_srcu_struct()` and successful callback invocation after `call_srcu()` or `synchronize_srcu()`.
- `synchronize_srcu()` should complete by invoking `wakeme_after_rcu`; polling users should eventually see `poll_state_synchronize_srcu()` return true after `start_poll_synchronize_srcu()`.
- Early boot behavior is validated when callbacks queued before `srcu_init_done` are later scheduled from `srcu_init()` without being lost.
