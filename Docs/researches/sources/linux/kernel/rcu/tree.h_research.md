# Research: sources/linux/kernel/rcu/tree.h

## Purpose

`tree.h` defines the internal data model and shared declarations for Tree RCU. It is not a public API header; it describes the `rcu_node` hierarchy, per-CPU `rcu_data`, global `rcu_state`, GP state flags, NOCB constants, synchronize_rcu batching nodes, RCU naming macros, and forward declarations consumed by the implementation fragments included into `tree.c`.

## Important APIs and Data Structures

- `struct rcu_exp_work` packages a sequence number and `kthread_work` item for expedited GP workers.
- `RCU_KTHREAD_*` constants describe kthread states used for tracing and diagnostics.
- `struct rcu_node` is the combining-tree node. It holds normal GP fields (`gp_seq`, `gp_seq_needed`, `qsmask`, `qsmaskinit`, `qsmaskinitnext`), expedited GP fields (`expmask`, `expmaskinit`, `expmaskinitnext`, `exp_lock`, `exp_wq`, `exp_poll_*`, `rew`, `exp_kworker`), CPU range metadata (`grplo`, `grphi`, `grpnum`, `grpmask`, `level`, `parent`), callback-overload masks, hotplug/offline state, blocked-reader task lists, boosting state, and nocb wait queues when configured.
- `leaf_node_cpu_bit(rnp, cpu)` maps a global CPU ID into the bit position used by an `rcu_node` leaf mask.
- `union rcu_noqs` combines normal and expedited per-CPU quiescent-state-needed bits in one small field.
- `struct rcu_snap_record` stores cputime, interrupt, softirq, context-switch, jiffies, and GP sequence snapshots for stall diagnostics.
- `DEFER_QS_IDLE` and `DEFER_QS_PENDING` describe deferred quiescent-state irq_work state.
- `struct rcu_data` is per-CPU RCU state. It tracks GP sequence visibility, quiescent-state needs, callback segmentation, dyntick snapshots, barrier and expedited data, optional NOCB state, per-CPU kthread state, stall diagnostics, lazy callback length, and CPU ID.
- `RCU_NOCB_WAKE_*` values classify deferred NOCB wakeups.
- `RCU_JIFFIES_TILL_FORCE_QS`, `RCU_JIFFIES_FQS_DIV`, and `RCU_STALL_RAT_DELAY` provide timing constants for force-QS and stall handling.
- `struct sr_wait_node`, `SR_MAX_USERS_WAKE_FROM_GP`, and `SR_NORMAL_GP_WAIT_HEAD_MAX` support batched `synchronize_rcu()` wakeups.
- `struct rcu_state` is global Tree RCU state: the dense `rcu_node` array, level pointers, CPU counts, root-lock-protected GP fields, barrier fields, expedited fields, stall/FQS timing, hotplug offline lock, synchronize_rcu request lists, cleanup work, and optional NOCB mutex/setup flag.
- `RCU_GP_FLAG_*` values command the GP kthread; `RCU_GP_*` values describe GP kthread state for tracing and diagnostics.
- `RCU_NAME`, `RCU_NAME_RAW`, and `RCU_ABBR` select `rcu_preempt` or `rcu_sched` naming depending on configuration and tracing.

## Control Flow

This header does not execute code directly, but it defines the state transitions that `tree.c` and included fragments implement. Normal grace periods start by advancing `rcu_state.gp_seq`, copying per-node `qsmaskinit` to `qsmask`, and setting `rcu_data.cpu_no_qs.b.norm` for CPUs covered by leaf masks. CPUs report quiescent states by clearing their leaf bit, and empty child masks propagate upward through `rcu_node.grpmask` until the root can complete the GP.

Expedited grace periods reuse the same tree with separate `expmask` and `exp_tasks` state. `tree_exp.h` resets `expmask` from `expmaskinit`, sends IPIs or detects idle/offline CPUs, clears leaf bits, and wakes waiters on `exp_wq` once `sync_rcu_exp_done()` sees no mask or task blockers.

Callback flow is centered on `rcu_data.cblist`. Callbacks enter segmented lists, receive GP sequence numbers, move to ready segments when node `gp_seq` advances, and are invoked by per-CPU core execution unless offloaded to NOCB state. The global `rcu_state` GP fields record when the GP kthread should start, force quiescent states, or clean up.

CPU hotplug changes are represented first in leaf `qsmaskinitnext` and `expmaskinitnext`, then folded into active masks at GP or expedited-GP reset time. The `ofl_lock` and node locks coordinate offline CPUs with concurrent quiescent-state reporting.

## Dependencies

The header includes cacheline, kthread, spinlock, rtmutex, thread, cpumask, seqlock, swait, and RCU node geometry definitions plus `rcu_segcblist.h`. Its structures embed kernel list heads, wait queues, raw spinlocks, regular spinlocks, mutexes, rtmutexes, task pointers, work items, timers, irq_work, and per-configuration NOCB fields. It forward-declares functions supplied by `tree.c`, `tree_exp.h`, `tree_stall.h`, `tree_nocb.h`, and `tree_plugin.h`, so type changes here can affect the entire Tree RCU compilation unit.

## Integration Points

`tree.c` uses this header as its central schema for normal GP, callback, barrier, hotplug, and initialization logic. `tree_exp.h` uses the expedited fields in `rcu_node`, `rcu_data`, and `rcu_state`. Stall-detection code uses `rcu_snap_record`, `last_sched_clock`, irq_work state, and GP timing fields. NOCB code uses the optional wake queues, locks, bypass list, kthread pointers, and `RCU_NOCB_WAKE_*` levels. Preemptible-RCU plugin code uses blocked task lists, boost task pointers, `boost_mtx`, and boosting kthread fields. Tracing relies on `RCU_NAME` and kthread/GP state constants.

## Risks

Changing field layout, lock ownership, or mask semantics can break subtle ordering guarantees in Tree RCU. `rcu_node` masks are node-local rather than global CPU masks, so incorrect use of `leaf_node_cpu_bit()` or `grpmask` can clear or wait on the wrong CPU. Several fields are protected by different locks: root `rcu_node` lock for many `rcu_state` GP fields, per-node locks for masks and blocked tasks, `barrier_mutex` plus `barrier_lock` for barrier state, `exp_mutex` and per-node `exp_lock` for expedited GPs, and nocb locks for offloaded callbacks. Cacheline alignment annotations are performance-sensitive and also reduce false sharing on large systems. Conditional fields under `CONFIG_RCU_NOCB_CPU`, `CONFIG_PREEMPT_RCU`, and hotplug-related paths mean a change can compile in one configuration but fail or misbehave in another.

## Test and Build Signals

Build validation should compile configurations with and without preemptible RCU, callback offloading, CPU hotplug, tracing, stall diagnostics, expedited kthreads, strict grace periods, and RT preemption. Runtime signals include correct boot-time tree geometry, successful `dump_tree` output when requested, stable GP sequence propagation, correct callback queue advancement, no lockdep class warnings for `rcu_node` or FQS locks, no stalled expedited wait queues, and no CPU hotplug mask inconsistencies. RCU torture, callback flood tests, NOCB tests, and CPU hotplug stress are the most relevant behavioral checks for structures defined here.
