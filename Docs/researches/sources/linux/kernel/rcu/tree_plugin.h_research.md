# Research: sources/linux/kernel/rcu/tree_plugin.h

## Purpose
`tree_plugin.h` provides Tree RCU behavior that varies by configuration, especially preemptible RCU, non-preemptible RCU, RCU priority boosting, callback kthread setup, and NO_HZ_FULL grace-period kthread affinity. It is an internal header included by Tree RCU core code to splice in the correct implementation without exposing these helpers as public APIs.

## Important APIs/Data Structures
- `rcu_rdp_is_offloaded()` safely tests `rdp->cblist` offload state and enforces lockdep rules around NOCB state.
- `rcu_bootup_announce()` and `rcu_bootup_announce_oddness()` print the selected Tree RCU flavor and non-default settings.
- In `CONFIG_PREEMPT_RCU`, task blocking is tracked through `task_struct::rcu_read_lock_nesting`, `rcu_read_unlock_special`, `rcu_blocked_node`, and `rcu_node::blkd_tasks`, `gp_tasks`, `exp_tasks`, and `boost_tasks`.
- `__rcu_read_lock()`, `__rcu_read_unlock()`, `rcu_note_context_switch()`, `rcu_preempt_deferred_qs()`, and `exit_rcu()` implement preemptible RCU reader accounting and deferred quiescent-state reporting.
- In non-preemptible builds, `rcu_qs()`, `rcu_all_qs()`, and `rcu_note_context_switch()` provide CPU-based quiescent-state reporting without blocked reader lists.
- Under `CONFIG_RCU_BOOST`, `rcu_boost_kthread()`, `rcu_boost()`, `rcu_initiate_boost()`, and `rcu_spawn_one_boost_kthread()` manage priority boosting for readers blocking grace periods.
- `rcu_cpu_kthread_setup()`, `rcu_is_callbacks_kthread()`, `rcu_nohz_full_cpu()`, and `rcu_bind_gp_kthread()` connect RCU core processing to scheduler/kthread policy.

## Control Flow
For preemptible RCU, `__rcu_read_lock()` increments the current task nesting count. If a task is context-switched while nested, `rcu_note_context_switch()` locks the leaf `rcu_node`, marks the task as blocked, and calls `rcu_preempt_ctxt_queue()` to position it on `blkd_tasks` relative to current normal and expedited grace-period waiters. The CPU can then report its own quiescent state because the task now carries the dependency.

`__rcu_read_unlock()` decrements nesting. On the outermost unlock, any `rcu_read_unlock_special` bits trigger `rcu_read_unlock_special()`, which either defers work through softirq, reschedule, or irq-work when the context is unsafe, or calls `rcu_preempt_deferred_qs_irqrestore()` immediately. That function clears special bits, reports CPU expedited states, removes blocked tasks from `blkd_tasks`, advances `gp_tasks`/`exp_tasks` pointers, reports unblocked quiescent states, and releases any boost mutex effect.

In non-preemptible builds, the blocked-task machinery compiles to empty checks, and context-switch/tick paths call `rcu_qs()` or `rcu_momentary_eqs()` to report CPU quiescent states directly.

When priority boosting is enabled, a grace period records a future boost time. If tasks remain blocked after that time, or if an expedited GP needs them, `rcu_initiate_boost()` wakes a per-node boost kthread. The boost kthread uses an rtmutex proxy to temporarily boost the blocking task until it exits its outer RCU read-side critical section.

## Dependencies
- Tree RCU core state, including `struct rcu_state`, `struct rcu_data`, `struct rcu_node`, sequence helpers, expedited GP helpers, and callback/kthread state.
- Scheduler and task internals: context-switch hooks, task lists, `set_need_resched_current()`, irq work, preempt count, softirq state, task CPU affinity, and task exit hooks.
- Locking primitives: raw rcu-node spinlocks, lockdep, rtmutex internals for boosting, and memory-ordering barriers.
- Configuration gates: `CONFIG_PREEMPT_RCU`, `CONFIG_RCU_BOOST`, `CONFIG_NO_HZ_FULL`, `CONFIG_RCU_NOCB_CPU`, `CONFIG_PREEMPT_COUNT`, `CONFIG_RCU_STRICT_GRACE_PERIOD`, and `CONFIG_IRQ_WORK`.

## Integration Points
- Scheduler context-switch and tick paths call `rcu_note_context_switch()` and `rcu_flavor_sched_clock_irq()`.
- Public RCU read-side primitives route to `__rcu_read_lock()` and `__rcu_read_unlock()` in preemptible configurations.
- Expedited GP code consumes `exp_tasks`, `expmask`, and deferred QS reports from this file.
- RCU stall diagnostics use `rcu_preempt_blocked_readers_cgp()` and `dump_blkd_tasks()` to explain blocked readers.
- NOCB code uses `rcu_rdp_is_offloaded()` and callback-kthread identification helpers.
- NO_HZ_FULL housekeeping uses `rcu_nohz_full_cpu()` and `rcu_bind_gp_kthread()` to reduce isolated-CPU disturbance.

## Risks
- The `rcu_preempt_ctxt_queue()` decision table is correctness-critical; wrong insertion order can either delay grace periods unnecessarily or end one while a reader still blocks it.
- Deferred QS handling depends on context checks for interrupts, softirqs, preemption, NMIs, and irq-work availability; mistakes can cause missed expedited completions or unsafe locking.
- Boosting relies on rtmutex proxy ownership and precise removal from blocked-task lists; bugs can leave tasks boosted or fail to solve priority inversion.
- Non-preemptible stubs must preserve the semantics expected by shared Tree RCU code while doing minimal work.
- Lockdep assertions document required protection for offload state; ignoring them can race NOCB toggles.

## Test/Build Signals
- Build matrix should include preemptible, non-preemptible, strict-GP, boost, NO_HZ_FULL, and NOCB configurations.
- RCU torture and preemption-heavy workloads should exercise blocked reader enqueue/dequeue, expedited GP completion, and `exit_rcu()`.
- Real-time or priority-inversion tests are needed for `CONFIG_RCU_BOOST` behavior and deboosting on unlock.
- Stall-warning output should not report lingering `gp_tasks` after a grace period completes.
- Lockdep and PROVE_RCU builds should catch unsafe offload-state reads and mismatched read lock nesting.
