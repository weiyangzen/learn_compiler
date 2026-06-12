# Research: sources/linux/kernel/rcu/tree.c

## Purpose

`tree.c` is the main implementation of Linux Tree RCU. It owns the global `rcu_state`, per-CPU `rcu_data`, normal grace-period kthread, callback queueing and invocation, quiescent-state reporting, CPU hotplug handling, synchronous and polled RCU wait APIs, and `rcu_barrier()` callback flushing. The file is the integration point that initializes the RCU combining tree and then includes the stall, expedited, nocb, and preempt/plugin portions at the end.

## Important APIs and Data Structures

- `static DEFINE_PER_CPU_SHARED_ALIGNED(struct rcu_data, rcu_data)` stores all per-CPU Tree RCU state declared in `tree.h`.
- `static struct rcu_state rcu_state` stores the global combining tree, grace-period counters, wait queues, barrier state, expedited state, hotplug lock, and synchronize_rcu batching state.
- Exported status helpers include `rcu_get_gpwrap_count()`, `rcu_get_gp_kthreads_prio()`, `rcu_get_gp_seq()`, `rcu_exp_batches_completed()`, `rcutorture_get_gp_data()`, `rcutorture_gather_gp_seqs()`, and `rcutorture_format_gp_seqs()`.
- Core public RCU APIs implemented here include `call_rcu()`, optional `call_rcu_hurry()`, `synchronize_rcu()`, `get_state_synchronize_rcu()`, `get_state_synchronize_rcu_full()`, `start_poll_synchronize_rcu()`, `start_poll_synchronize_rcu_full()`, `poll_state_synchronize_rcu()`, `poll_state_synchronize_rcu_full()`, `cond_synchronize_rcu()`, `cond_synchronize_rcu_full()`, `rcu_barrier()`, and `rcu_force_quiescent_state()`.
- Per-CPU execution paths are driven by `rcu_sched_clock_irq()`, `rcu_core()`, `invoke_rcu_core()`, `rcu_core_si()`, and optionally per-CPU `rcuc` kthreads from `rcu_cpu_thread_spec`.
- Grace-period machinery centers on `rcu_start_this_gp()`, `rcu_gp_kthread_wake()`, `rcu_gp_init()`, `rcu_gp_fqs_loop()`, `rcu_gp_cleanup()`, and the `rcu_gp_kthread()` loop.
- Callback management uses `rcu_segcblist` through `rcutree_enqueue()`, `rcu_accelerate_cbs()`, `rcu_advance_cbs()`, `rcu_do_batch()`, overload tracking in `check_cb_ovld*()`, and lazy/offloaded callback handoff hooks.
- CPU hotplug APIs include `rcutree_prepare_cpu()`, `rcutree_online_cpu()`, `rcutree_report_cpu_starting()`, `rcutree_report_cpu_dead()`, `rcutree_migrate_callbacks()`, `rcutree_dead_cpu()`, `rcutree_dying_cpu()`, and `rcutree_offline_cpu()`.
- Boot setup uses `rcu_init_geometry()`, `rcu_init_one()`, `rcu_init()`, `rcu_scheduler_starting()`, and the early initcall `rcu_spawn_gp_kthread()`.

## Control Flow

Initialization starts in `rcu_init()`: early tests and boot announcements run, module parameters are sanitized, tree geometry is calculated, `rcu_init_one()` lays out and initializes the `rcu_node` hierarchy, the boot CPU is prepared and reported online, workqueues are allocated, and an initial expedited polled GP is kicked. `rcu_scheduler_starting()` transitions out of inactive boot mode, and `rcu_spawn_gp_kthread()` later creates the normal GP kthread plus nocb/core/expedited workers.

Normal callback enqueue starts at `call_rcu()` or `call_rcu_hurry()`, which validate the `rcu_head`, record debug/KASAN state, select the current `rcu_data`, check overload, and either hand off to NOCB code or enqueue into the local segmented callback list with `call_rcu_core()`. `call_rcu_core()` may invoke RCU core immediately if the CPU is in an extended quiescent state and may accelerate callbacks or force a quiescent-state scan when queues grow too large.

Grace-period requests funnel through `rcu_start_this_gp()`. The request propagates from the leaf `rcu_node` toward the root via `gp_seq_needed`, records `RCU_GP_FLAG_INIT` in `rcu_state.gp_flags` when a new GP must start, and wakes the GP kthread through `rcu_gp_kthread_wake()`.

The GP kthread repeatedly waits for `RCU_GP_FLAG_INIT`, calls `rcu_gp_init()`, runs `rcu_gp_fqs_loop()`, and finishes with `rcu_gp_cleanup()`. Initialization starts a new `rcu_state.gp_seq`, folds buffered CPU hotplug state into `qsmaskinit`, sets each node's `qsmask`, records blocked preemptible readers, initializes stall timing, and reports already-offline CPUs. The FQS loop waits until either the root mask and blocked-reader state are clear or forcing is due, then snapshots or rechecks dynticks and offline state. Cleanup propagates completed `gp_seq` to nodes, advances callback lists, clears overload bits, wakes synchronize_rcu waiters, and starts another GP if cleanup found future requests.

Quiescent states are reported from scheduler-clock/core paths into `rcu_report_qs_rdp()` and then up the combining tree by `rcu_report_qs_rnp()`. When a node's mask clears, its parent bit is cleared; when the root clears and no current GP-blocking tasks remain, `rcu_report_qs_rsp()` wakes the GP kthread for cleanup.

`synchronize_rcu()` either treats early boot as a vacuous GP, delegates to expedited mode when global policy requests it, or uses `synchronize_rcu_normal()`. The normal batched path appends a request to `rcu_state.srs_next`, starts/polls a GP, and waits for completion; GP cleanup moves requests through wait/done lists and schedules cleanup work when direct wakeups are limited.

`rcu_barrier()` serializes with `barrier_mutex`, starts a barrier sequence, entrains one callback on every CPU that has pending callbacks, waits for those barrier callbacks to decrement `barrier_cpu_count`, and then ends the barrier sequence. CPU hotplug paths maintain RCU's masks around online/offline transitions and migrate callbacks off outgoing CPUs when hotplug support is enabled.

## Dependencies

This file depends heavily on kernel primitives: raw spinlocks, mutexes, completions, wait queues and swait queues, kthreads, workqueues, softirqs, irq_work, timers, per-CPU storage, CPU hotplug, scheduler state, context tracking, tick/nohz support, tracepoints, lockdep, KASAN, memory barriers, and module parameters. Within the RCU subsystem it relies on `tree.h` for state structures, `rcu.h` for shared helpers, `rcu_segcblist` for callback segmentation, and included companion implementation headers `tree_stall.h`, `tree_exp.h`, `tree_nocb.h`, and `tree_plugin.h`.

## Integration Points

The file exports the core Tree RCU API used by kernel subsystems to defer destruction (`call_rcu()`), wait for readers (`synchronize_rcu()` and conditional/polled variants), and flush outstanding callbacks (`rcu_barrier()`). It integrates with rcutorture through exported state and torture wait hooks, with power management by expediting GPs during suspend/hibernate preparation, with CPU hotplug through `rcutree_*` callbacks, with nohz/full-dynticks by forcing ticks or recording dyntick snapshots, and with tracing through `trace_rcu_*` events. The final includes make this file the compilation unit that binds normal, expedited, stall-detection, NOCB, and preemptible-reader behavior together.

## Risks

The main risks are concurrency and ordering regressions. `gp_seq`, `qsmask`, `qsmaskinitnext`, and callback list transitions rely on specific lock nesting, interrupt state, and memory-barrier pairs; changing ordering can miss a CPU, complete a GP too early, or delay callbacks indefinitely. CPU hotplug is especially fragile because `rcu_gp_init()` must sequence GP start before scanning online masks, and offline CPUs may still need quiescent-state reporting or blocked-task handling. Callback offload paths require the right nocb locks and are intentionally avoided in some fast paths because taking them under flood conditions is costly. Stall, overload, lazy callback, and strict-GP parameters alter timing and can expose races hidden in common configurations. `rcu_barrier()` has separate sequencing from grace periods and must correctly handle offline/offloaded CPUs or it can return before callbacks are invoked.

## Test and Build Signals

Build signals include successful compilation across `CONFIG_PREEMPT_RCU`, `CONFIG_RCU_NOCB_CPU`, `CONFIG_RCU_LAZY`, `CONFIG_HOTPLUG_CPU`, `CONFIG_NO_HZ_FULL`, `CONFIG_RCU_STRICT_GRACE_PERIOD`, and `CONFIG_PREEMPT_RT` combinations, because many paths are conditional. Runtime signals include clean boot through `rcu_init()`, successful creation of GP/core/expedited/nocb kthreads, no RCU CPU stall warnings, no lockdep warnings from illegal synchronize calls or offline CPU use, no callback leaks or double enqueue reports, and stable CPU hotplug cycles. Functional validation should exercise `call_rcu()` callback completion, `synchronize_rcu()` and polled wait APIs, `rcu_barrier()` under queued callbacks, rcutorture grace-period sequences, lazy callback hurry/relax behavior, and suspend/hibernate expedite transitions.
