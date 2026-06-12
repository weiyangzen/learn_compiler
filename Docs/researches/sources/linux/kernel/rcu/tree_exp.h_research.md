# Research: sources/linux/kernel/rcu/tree_exp.h

## Purpose

`tree_exp.h` implements Tree RCU expedited grace periods inside the `tree.c` compilation unit. Expedited GPs provide the same ordering semantics as normal `synchronize_rcu()` but actively drive progress by snapshotting the expedited sequence, selecting currently relevant CPUs and blocked tasks, sending IPIs or detecting idle/offline CPUs, waiting for expedited quiescent states, reporting stalls, and waking tasks that piggyback on the completed expedited GP.

## Important APIs and Data Structures

- Sequence helpers `rcu_exp_gp_seq_start()`, `rcu_exp_gp_seq_endval()`, `rcu_exp_gp_seq_end()`, `rcu_exp_gp_seq_snap()`, and `rcu_exp_gp_seq_done()` operate on `rcu_state.expedited_sequence` and the expedited polled snapshot.
- Tree reset and completion helpers include `sync_exp_reset_tree_hotplug()`, `sync_exp_reset_tree()`, `sync_rcu_exp_done()`, and `sync_rcu_exp_done_unlocked()`.
- Reporting helpers include `__rcu_report_exp_rnp()`, `rcu_report_exp_rnp()`, `rcu_report_exp_cpu_mult()`, and `rcu_report_exp_rdp()`, which clear expedited bits and propagate completion up the `rcu_node` tree.
- `exp_funnel_lock()` lets concurrent callers either piggyback on an existing expedited GP or become the owner by acquiring `rcu_state.exp_mutex`.
- CPU selection is handled by `__sync_rcu_exp_select_node_cpus()`, `sync_rcu_exp_select_node_cpus()`, `sync_rcu_exp_select_cpus_queue_work()`, `sync_rcu_exp_select_cpus_flush_work()`, and `sync_rcu_exp_select_cpus()`.
- Wait and wake logic lives in `synchronize_rcu_expedited_wait_once()`, `synchronize_rcu_expedited_wait()`, `rcu_exp_wait_wake()`, and `rcu_exp_sel_wait_wake()`.
- `rcu_exp_handler()` is the remote IPI handler, with separate implementations for `CONFIG_PREEMPT_RCU` and non-preemptible RCU.
- Stall diagnostics use `synchronize_rcu_expedited_stall()`, `rcu_print_task_exp_stall()`, and `rcu_exp_print_detail_task_stall_rnp()`.
- Public exported APIs are `synchronize_rcu_expedited()`, `start_poll_synchronize_rcu_expedited()`, `start_poll_synchronize_rcu_expedited_full()`, `cond_synchronize_rcu_expedited()`, and `cond_synchronize_rcu_expedited_full()`.
- `sync_rcu_do_polled_gp()` backs expedited polled GP work queued on per-node `exp_poll_wq`.

## Control Flow

An expedited wait starts in `synchronize_rcu_expedited()`. Early boot can complete a vacuous GP by directly advancing sequence state. If global policy forbids expedited GPs, the function falls back to `synchronize_rcu_normal()`. Otherwise it snapshots the expedited sequence with `rcu_exp_gp_seq_snap()` and calls `exp_funnel_lock()`.

`exp_funnel_lock()` records the request in per-node `exp_seq_rq` fields while walking toward the root. If another task has already requested or completed a sufficient expedited GP, the caller waits on the appropriate per-node wait queue or returns immediately. The task that reaches ownership starts `rcu_state.expedited_sequence` and holds `rcu_state.exp_mutex` while the GP is driven.

The owner either runs `rcu_exp_sel_wait_wake()` directly during scheduler initialization or queues `wait_rcu_exp_gp()` on the expedited GP kworker. Selection begins with `sync_exp_reset_tree()`, which refreshes hotplug-derived `expmaskinit` state and copies it into each node's `expmask`, also marking preempted reader tasks via `exp_tasks` on leaf nodes.

`sync_rcu_exp_select_cpus()` processes each leaf node, using per-leaf workers when available. `__sync_rcu_exp_select_node_cpus()` checks each CPU covered by the leaf's `expmask`: the current CPU, offline CPUs, and CPUs already in extended quiescent states are accumulated for local reporting; remaining CPUs receive `smp_call_function_single()` with `rcu_exp_handler()`. IPI failure is treated as a possible hotplug race and retried or converted into offline quiescent-state reporting.

The IPI handler reports immediately if the CPU is not in an RCU read-side critical section and is in a context that can report. Otherwise it sets `cpu_no_qs.b.exp`, `rcu_urgent_qs`, and, for preemptible readers, `exp_hint` so that a later unlock or scheduler path reports the expedited quiescent state.

As CPUs or tasks report, `rcu_report_exp_cpu_mult()` and `__rcu_report_exp_rnp()` clear leaf bits and propagate cleared child bits upward. When the root has no `expmask` and no `exp_tasks`, `synchronize_rcu_expedited_wait()` returns. `rcu_exp_wait_wake()` then ends the expedited sequence, updates `exp_seq_rq` to prevent wrap-related waits, wakes all waiters on indexed `exp_wq` queues, and releases wake serialization. The original `synchronize_rcu_expedited()` waiter observes completion and unlocks `exp_mutex`.

The polled expedited API snapshots normal RCU state through `get_state_synchronize_rcu()`, records a needed sequence in the leaf `exp_seq_poll_rq`, and queues `sync_rcu_do_polled_gp()` on `rcu_gp_wq`. That worker repeatedly runs expedited GPs until `poll_state_synchronize_rcu()` says the requested cookie has completed.

## Dependencies

This header depends on `tree.c` and `tree.h` definitions being in the same compilation unit, including `rcu_state`, `rcu_data`, `rcu_node`, `rcu_get_root()`, normal polling helpers, scheduler/boot state, nohz/tick helpers, stall settings, and preemptible-reader hooks. It uses console and lockdep headers directly, plus kernel wait queues, swait queues, kthread workers, workqueues, raw spinlocks, mutexes, memory barriers, context tracking, IPIs, task dumping, and tracepoints.

## Integration Points

`synchronize_rcu()` may route to `synchronize_rcu_expedited()` when GP policy requests expediting. Power-management notification in `tree.c` temporarily expedites GPs during suspend and hibernation preparation. The exported expedited polling and conditional APIs integrate with callers that want nonblocking or opportunistic waits. Expedited reporting shares `rcu_data.cpu_no_qs`, `rcu_node` masks, blocked-task lists, nohz tick forcing, and stall reporting with normal Tree RCU. Worker creation for `rcu_exp_gp_kworker` and per-node `exp_kworker` is handled from `tree.c` initialization and hotplug setup.

## Risks

Expedited GPs are latency-sensitive and intentionally aggressive, so bugs can either harm real-time workloads or violate RCU ordering. Risks include missing a CPU during hotplug mask refresh, clearing `expmask` before a CPU or blocked task has actually passed through a quiescent state, deadlocking by flushing work on the same kthread worker, mishandling early boot when workers do not exist, and failing to serialize sequence start/end with `exp_mutex` and `exp_wake_mutex`. The preemptible and non-preemptible `rcu_exp_handler()` variants have different conditions for immediate reporting versus deferred quiescent states. NO_HZ_FULL support temporarily forces ticks for CPUs delaying an expedited GP and must clear those dependencies when CPUs report. Stall diagnostics run in emergency console contexts and should avoid making stalled systems worse.

## Test and Build Signals

Build coverage should include `CONFIG_PREEMPT_RCU` on and off, `CONFIG_RCU_EXP_KTHREAD`, CPU hotplug, NO_HZ_FULL, stall diagnostics, and early-boot configurations where workers are not yet available. Runtime signals include successful `synchronize_rcu_expedited()` completion under callback/read-side load, correct piggybacking of concurrent expedited callers, no hangs on `exp_wq`, no false lockdep warnings for expedited waits inside read-side sections, and clean behavior through CPU online/offline races. Useful stress checks include rcutorture expedited scenarios, repeated `start_poll_synchronize_rcu_expedited()` polling, forced expedited stalls for diagnostic output, and suspend/hibernate paths that toggle expedited GP policy.
