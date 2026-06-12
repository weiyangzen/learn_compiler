# Research: sources/linux/kernel/sched/core.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d1a08fa02e03_0001: lines 1-9876
- chunk_a516c9d23417_0002: lines 9877-11236

## Synthesized Findings

### chunk_d1a08fa02e03_0001 lines 1-9876

# Chunk Research: chunk_d1a08fa02e03_0001

Source: `sources/linux/kernel/sched/core.c`
Line range: 1-9876

## Scope

This chunk covers the Linux scheduler core from file setup through the beginning of CFS bandwidth cgroup controls. It includes exported scheduler tracepoints, per-CPU runqueue storage, runqueue locking, rq clock maintenance, wake queues, rescheduling, nohz support, utilization clamping, enqueue/dequeue primitives, CPU affinity and migration, wakeup paths, fork/new-task setup, preemption notifier hooks, context switching, scheduler tick handling, preemption model plumbing, I/O scheduling wrappers, task-state diagnostics, idle and CPU hotplug setup, scheduler initialization, debug atomic-sleep checks, and most of the CPU cgroup/task-group management up to `tg_get_cfs_burst()`.

## APIs and Entry Points

- Tracepoint exports: `ipi_send_cpu`, `ipi_send_cpumask`, PELT/utilization tracepoints, scheduler-entry/exit tracepoints, need-resched tracepoint, and deadline server tracepoints are exported for modules and instrumentation.
- Global scheduler state: `runqueues`, `sched_rnd_state`, `sysctl_sched_features`, `sysctl_resched_latency_warn_ms`, `sysctl_resched_latency_warn_once`, `sysctl_sched_nr_migrate`, and `scheduler_running`.
- Core scheduling APIs under `CONFIG_SCHED_CORE`: `sched_core_enqueue()`, `sched_core_dequeue()`, `sched_core_get()`, `sched_core_put()`, plus CPU-start/deactivate/dying helpers and core-wide `pick_next_task()`.
- Runqueue and task locking APIs: `raw_spin_rq_lock_nested()`, `raw_spin_rq_trylock()`, `double_rq_lock()`, `___task_rq_lock()`, and `_task_rq_lock()`.
- Clock and tick APIs: `update_rq_clock()`, `hrtick_start()`, `sched_tick()`, nohz remote tick helpers, and `sched_tick_offload_init()`.
- Wake queue and wakeup APIs: `wake_q_add()`, `wake_q_add_safe()`, `wake_up_q()`, `resched_curr()`, `resched_curr_lazy()`, `resched_cpu()`, `wake_up_nohz_cpu()`, `try_to_wake_up()`, `wake_up_process()`, `wake_up_state()`, `default_wake_function()`, and `wake_up_new_task()`.
- Task runqueue APIs: `enqueue_task()`, `dequeue_task()`, `activate_task()`, `deactivate_task()`, `task_curr()`, `wakeup_preempt()`, `wait_task_inactive()`, and `task_call_func()`.
- Affinity and migration APIs: `migrate_disable()`, `migrate_enable()`, `___migrate_enable()`, `set_cpus_allowed_common()`, `set_cpus_allowed_force()`, `dup_user_cpus_ptr()`, `release_user_cpus_ptr()`, `__set_cpus_allowed_ptr()`, `set_cpus_allowed_ptr()`, `force_compatible_cpus_allowed_ptr()`, `relax_compatible_cpus_allowed_ptr()`, `set_task_cpu()`, NUMA `migrate_swap()`, `kick_process()`, `sched_exec()`, and `migrate_task_to()`.
- Fork/setup APIs: `sched_fork()`, `sched_cgroup_fork()`, `sched_cancel_fork()`, `sched_post_fork()`, and `to_ratio()`.
- Context-switch and scheduling APIs: `schedule_tail()`, `schedule()`, `schedule_idle()`, `schedule_user()`, `schedule_preempt_disabled()`, `schedule_rtlock()`, `preempt_schedule()`, `preempt_schedule_notrace()`, `preempt_schedule_irq()`, and `do_task_dead()`.
- Statistics and query APIs: `nr_running()`, `single_task_running()`, `nr_context_switches_cpu()`, `nr_context_switches()`, `nr_iowait_cpu()`, `nr_iowait()`, `task_sched_runtime()`, `cpu_curr_snapshot()`, and `get_wchan()`.
- Dynamic preemption/sysctl APIs: `sched_dynamic_mode()`, `sched_dynamic_update()`, `preempt_model_str()`, NUMA balancing sysctl handler, schedstats sysctl handler, and uclamp sysctl handler.
- Diagnostics APIs: `sched_show_task()`, `show_state_filter()`, `__might_sleep()`, `__might_resched()`, `__cant_sleep()`, `__cant_migrate()`, and `normalize_rt_tasks()`.
- CPU lifecycle APIs: `init_idle()`, `sched_cpu_activate()`, `sched_cpu_deactivate()`, `sched_cpu_starting()`, `sched_cpu_wait_empty()`, `sched_cpu_dying()`, `sched_init_smp()`, `sched_init()`, and `migration_init()`.
- CPU cgroup/task-group APIs: `sched_create_group()`, `sched_online_group()`, `sched_destroy_group()`, `sched_release_group()`, `sched_move_task()`, CPU cgroup css lifecycle callbacks, cgroup attach/cancel hooks, uclamp cgroup file handlers, group weight read/write, and the start of CFS bandwidth controls through `tg_get_cfs_burst()`.

## Control Flow

The normal scheduling flow is centered on `__schedule()`. Public scheduling wrappers prepare the call with preemption disabled, optional worker/IO plug handling, and mode selection. `__schedule()` records trace entry, validates context, disables IRQs, locks the local rq, updates clocks, optionally blocks the previous task, picks a next task, updates `rq->curr`, accounts PSI and switch stats, emits `trace_sched_switch`, and calls `context_switch()`. If no task switch occurs, it runs balance callbacks, handles hrtick exit, and unlocks the rq directly.

Task selection first uses `__pick_next_task()`, which either fast-paths all-fair runqueues through `pick_next_task_fair()` or walks active scheduler classes. With `CONFIG_SCHED_CORE`, `pick_next_task()` performs core-wide SMT selection using core cookies. It can force idle sibling CPUs when no compatible cookie task exists, tracks forced-idle accounting, stores sibling `core_pick` choices, and reschedules siblings to satisfy core-scheduling isolation.

Wakeup flow starts in `try_to_wake_up()`. Current-task wakeups are handled locklessly under program-order assumptions. Other wakeups take `p->pi_lock`, match `p->__state` or `p->saved_state`, handle already-runnable tasks through `ttwu_runnable()`, mark dequeued tasks `TASK_WAKING`, wait for or offload around `p->on_cpu`, select a target rq with `select_task_rq()`, migrate with `set_task_cpu()` if needed, and enqueue through either `ttwu_queue_wakelist()` or `ttwu_queue()`. `sched_ttwu_pending()` drains remote wake lists on the target CPU.

Enqueue/dequeue flow is intentionally layered. `activate_task()` calls `enqueue_task()` and sets `p->on_rq = TASK_ON_RQ_QUEUED`; `deactivate_task()` sets `TASK_ON_RQ_MIGRATING` before `dequeue_task()`. `enqueue_task()` updates rq clocks, uclamp rq state, scheduler-class state, PSI, sched-info, and core-scheduling rb-tree state. `dequeue_task()` reverses those in an order that preserves delayed dequeue and uclamp correctness.

Affinity changes flow through `__set_cpus_allowed_ptr()`, which locks the task and rq, intersects with `user_cpus_ptr` when applicable, validates against possible/active/online masks and `PF_NO_SETAFFINITY`, applies the sched-class `set_cpus_allowed()` callback, then delegates to `affine_move_task()`. Migration may be direct for queued tasks, deferred through `migration_pending`, or delegated to `migration_cpu_stop()` when the task is running, waking, or migration-disabled.

CPU hotplug flow uses `sched_cpu_activate()`, `sched_cpu_deactivate()`, `sched_cpu_starting()`, `sched_cpu_wait_empty()`, and `sched_cpu_dying()`. Down paths clear `cpu_active`, set `balance_push_callback`, synchronize RCU so wakeup/affinity paths stop targeting the CPU, offline the rq, deactivate sched_ext/core state, wait for the rq to drain, stop remote ticks, validate no tasks remain except stopper/current, fold load, clear hrtick, and reset core-scheduling ownership.

Fork flow is split across `sched_fork()`, `sched_cgroup_fork()`, `sched_post_fork()`, and `wake_up_new_task()`. New tasks are initialized as `TASK_NEW`, class and priority are normalized/reset as needed, cgroup/autogroup membership is selected, CPU is initially set without migration callbacks, sched-class fork hooks run, mm cid/uclamp/scx post-fork hooks run, and first wakeup selects placement then enqueues with `ENQUEUE_INITIAL`.

## State and Invariants

- `struct rq` is the central per-CPU state object. This chunk initializes and updates `rq->__lock`, `rq->curr`, `rq->donor`, `rq->idle`, class runqueues, `nr_running`, `nr_iowait`, `clock`, `clock_task`, PELT state, nohz flags, balance callbacks, core scheduling fields, hrtick state, hotplug wait state, and root-domain attachment.
- Task execution state relies on separate fields with distinct locking rules: `p->__state`, `p->saved_state`, `p->on_rq`, `p->on_cpu`, `task_cpu(p)`, `p->cpus_mask`, `p->cpus_ptr`, `p->wake_cpu`, `p->migration_pending`, and scheduling-class/private entities (`se`, `rt`, `dl`, `scx`).
- `p->pi_lock` serializes wakeups, state checks, affinity, and priority-inheritance changes. `rq->lock` serializes runqueue membership and scheduling-class structures. Combined `task_rq_lock()` is required when both task and rq state must be stable.
- `TASK_ON_RQ_MIGRATING` is a lockless coordination marker that allows migration without holding both rq locks continuously. Readers loop until migration completes.
- `p->on_cpu` uses release/acquire ordering between `finish_task()` and `try_to_wake_up()` to preserve program order when a sleeping task is woken on another CPU.
- Core scheduling maintains rb-trees of cookied tasks per core leader, `core_task_seq`, `core_pick_seq`, `core_sched_seq`, `core_cookie`, and forced-idle counters. Correctness depends on all SMT sibling rq locks mapping to a stable core lock while core scheduling is enabled.
- Uclamp state is split between task requests (`p->uclamp_req`), task effective active clamps (`p->uclamp`), per-rq bucket refcounts (`rq->uclamp`), system defaults, and optional task-group effective clamps. The static key `sched_uclamp_used` avoids fast-path overhead until userspace enables uclamp.
- Dynamic preemption state is represented by static calls or static keys for `cond_resched`, `might_resched`, `preempt_schedule`, `preempt_schedule_notrace`, `irqentry_exit_cond_resched`, and lazy preemption.
- Cgroup scheduler state includes `root_task_group`, `task_groups`, `task_group_cache`, task-group hierarchy links, fair/RT/ext group allocations, uclamp group clamps, cgroup attach hooks, and early CFS bandwidth fields.

## Dependencies

This chunk depends heavily on scheduler-internal headers and classes: `sched.h`, `stats.h`, `autogroup.h`, `pelt.h`, `smp.h`, `fair_sched_class`, `rt_sched_class`, `dl_sched_class`, `stop_sched_class`, `idle_sched_class`, and optional `ext_sched_class`. Many called functions are implemented in other scheduler files, including fair, RT, deadline, sched_ext, topology, cpuset, PELT, load average, and bandwidth code.

External kernel subsystem dependencies include cpusets, cgroups, workqueues, io_uring workers, block plugs, PSI, delay accounting, perf events, kcov, kprobes/nohz/tick, hrtimers, RCU, membarrier, mm context switching, NUMA balancing, stop-machine/cpu_stop, hotplug, sysctl/procfs, lockdep, tracepoints, rseq, paravirtual time accounting, IRQ time accounting, and architecture hooks (`switch_to`, `switch_mm_irqs_off`, `arch_start_context_switch`, capacity/pressure scaling).

Configuration gates materially change behavior: `CONFIG_SCHED_CORE`, `CONFIG_SCHED_PROXY_EXEC`, `CONFIG_UCLAMP_TASK`, `CONFIG_UCLAMP_TASK_GROUP`, `CONFIG_PREEMPT_DYNAMIC`, `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_RT`, `CONFIG_RT_MUTEXES`, `CONFIG_NO_HZ_COMMON`, `CONFIG_NO_HZ_FULL`, `CONFIG_HOTPLUG_CPU`, `CONFIG_CGROUP_SCHED`, `CONFIG_FAIR_GROUP_SCHED`, `CONFIG_RT_GROUP_SCHED`, `CONFIG_CFS_BANDWIDTH`, `CONFIG_GROUP_SCHED_WEIGHT`, `CONFIG_SCHED_CLASS_EXT`, `CONFIG_NUMA_BALANCING`, `CONFIG_SCHEDSTATS`, `CONFIG_DEBUG_ATOMIC_SLEEP`, and `CONFIG_KGDB_KDB`.

## Risks and Fragile Areas

- Wakeup/schedule ordering is barrier-sensitive. `try_to_wake_up()`, `__schedule()`, `finish_task()`, and `task_rq_lock()` rely on specific `smp_mb__after_spinlock()`, `smp_rmb()`, release/acquire, and control-dependency pairings.
- Affinity changes are self-concurrent and interact with migration-disabled regions. The `set_affinity_pending` lifetime is stack-backed for the first waiter and depends on refcount/completion coordination to avoid use-after-free.
- Core scheduling changes rq locking semantics by mapping sibling rqs to a shared core lock. Enabling/disabling uses static keys, RCU synchronization, and all-sibling locking; mistakes can corrupt lock ordering or leave stale core rb-tree state.
- Proxy execution, when enabled, intentionally keeps blocked mutex donors runnable and may migrate scheduling contexts toward owners. It temporarily drops and reacquires rq locks and must avoid stale `rq->donor`/class references while tasks can move.
- Uclamp fast paths are static-key gated and can be enabled after tasks are already enqueued. The code has defensive checks for unbalanced inc/dec, but bucket refcount and delayed-dequeue ordering remain sensitive.
- CPU hotplug relies on `cpu_active` becoming false before draining normal tasks. Wakeups, per-CPU kthreads, migration-disabled tasks, and stopper/hotplug threads are all special-cased.
- Context switching carries `rq->lock` across `switch_to()` and splits cleanup into `finish_task_switch()`. Bugs here can affect lockdep state, lazy mm drops, membarrier guarantees, task stack lifetime, or `TASK_DEAD` final puts.
- Scheduler tick and nohz-full remote ticks update stats and class time slices from different contexts. Remote tick state intentionally tolerates races but must avoid running on offline CPUs or proxy-exec assumptions.
- Cgroup task-group destruction is RCU-staged. `sched_release_group()` unlinks first, but fair/RT structures are freed after grace periods because stats and bandwidth walkers may still observe groups.
- The chunk ends in the middle of CFS bandwidth support, so invariants around `cfs_constraints_mutex`, `tg_set_cfs_bandwidth()`, and schedulability validation are only partially visible here.

## Unresolved Cross-Chunk References

- Lines after 9876 continue `tg_get_cfs_burst()` and the rest of CFS bandwidth schedulability, cgroup file definitions, v2 CPU controller files, CPU cgroup subsystem registration, mm cid code, and sched-change guards. This chunk sees declarations/calls such as `__cfs_schedulable()` but not all implementations.
- Scheduler class methods are invoked throughout but implemented elsewhere: `enqueue_task`, `dequeue_task`, `pick_next_task`, `pick_task`, `balance`, `task_tick`, `update_curr`, `select_task_rq`, `set_cpus_allowed`, `task_fork`, `task_woken`, `task_dead`, `migrate_task_rq`, and cgroup hooks.
- Fair scheduling helpers are external to this chunk: `pick_next_task_fair()`, `init_cfs_rq()`, `init_tg_cfs_entry()`, `sched_group_set_shares()`, `free_fair_sched_group()`, `alloc_fair_sched_group()`, `online_fair_sched_group()`, `unregister_fair_sched_group()`, CFS bandwidth refill/throttle functions, and delayed dequeue internals.
- RT/deadline helpers are external or partially external: RT group allocation/freeing, runtime bandwidth, `dl_bw_deactivate()`, deadline entity comparisons, DL server setup/stop, and RT attach validation.
- Sched_ext hooks are referenced but defined elsewhere: `scx_*` fork/cgroup/rq hooks, `scx_enabled()`, `task_on_scx()`, `scx_prio_less()`, `scx_can_stop_tick()`, `scx_allow_ttwu_queue()`, and `scx_switched_all()`.
- Architecture and memory-management hooks are assumed: `switch_to()`, `switch_mm_irqs_off()`, `membarrier_switch_mm()`, `mm_cid_switch_to()`, `rseq_sched_switch_event()`, `arch_scale_*`, and lazy TLB helpers.
- The debug and sysctl entry tables continue beyond this range for cgroup CPU controller files, so the complete user-visible CPU cgroup ABI cannot be fully described from this chunk alone.


### chunk_a516c9d23417_0002 lines 9877-11236

# Chunk Research: chunk_a516c9d23417_0002

Source: `sources/linux/kernel/sched/core.c`
Line range: 9877-11236

## Scope Summary

This chunk covers the tail of the scheduler cgroup control-file implementation, task/debug dump helpers, the exported nice-weight tables, the `sched_update_nr_running` trace wrapper, `CONFIG_SCHED_MM_CID` concurrency-ID management, and the `sched_change_begin()` / `sched_change_end()` helper pair used while changing task scheduling properties.

The first visible line is the end of `tg_get_cfs_burst()` from the preceding chunk, so the CFS bandwidth getter/setter context begins just before this range.

## APIs and Entry Points

### CFS and Group Bandwidth Cgroup APIs

- `normalize_cfs_quota(struct task_group *tg, struct cfs_schedulable_data *d)` normalizes a task-group quota/period pair to the internal ratio used for hierarchical CFS bandwidth feasibility.
- `tg_cfs_schedulable_down(struct task_group *tg, void *data)` is the downward visitor for `walk_tg_tree()`. It computes and stores `tg->cfs_bandwidth.hierarchical_quota`, enforcing parent/child quota constraints differently for cgroup v1 and cgroup v2.
- `__cfs_schedulable(struct task_group *tg, u64 period, u64 quota)` builds temporary schedulability data, converts nanoseconds to microseconds for finite quota, enters an RCU read section, and walks the task-group tree.
- `cpu_cfs_stat_show()` prints legacy CFS bandwidth stats: `nr_periods`, `nr_throttled`, `throttled_time`, optional schedstat `wait_sum`, `nr_bursts`, and `burst_time`.
- `throttled_time_self()` sums each possible CPU's `tg->cfs_rq[i]->throttled_clock_self_time` with `READ_ONCE()`.
- `cpu_cfs_local_stat_show()` prints legacy local CFS throttled time.
- `tg_bandwidth()` abstracts bandwidth reads. With `CONFIG_CFS_BANDWIDTH`, it calls CFS getters; otherwise it reads the sched_ext bandwidth fields under `tg->scx`.
- `tg_set_bandwidth()` is the shared bandwidth setter for legacy `cpu.cfs_*` and cgroup v2 `cpu.max` / `cpu.max.burst`. It validates root-group exclusion, usec-to-nsec overflow, period/quota lower and upper bounds, and burst constraints, then updates CFS bandwidth and sched_ext bandwidth.
- `cpu_period_read_u64()`, `cpu_quota_read_s64()`, `cpu_burst_read_u64()` expose bandwidth fields to cgroup control files.
- `cpu_period_write_u64()`, `cpu_quota_write_s64()`, `cpu_burst_write_u64()` preserve the other bandwidth fields, normalize negative quota to `RUNTIME_INF`, and call `tg_set_bandwidth()`.
- `cpu_period_quota_print()` and `cpu_period_quota_parse()` implement the cgroup v2 `cpu.max` textual format: finite quota or `max`, plus an optional period.
- `cpu_max_show()` and `cpu_max_write()` bind the parser/printer to `cpu.max`.

### RT, Weight, Idle, and Cgroup File Registration APIs

- RT group cgroup handlers map `rt_runtime_us` and `rt_period_us` reads/writes onto `sched_group_*rt*()` helpers.
- `rt_group_sched` is a static key controlled by the boot parameter `rt_group_sched=` through `setup_rt_group_sched()`.
- `cpu_rt_group_init()` adds legacy RT cftypes only if RT group scheduling is enabled.
- `cpu_idle_read_s64()` and `cpu_idle_write_s64()` expose task-group idle state. Writes update both fair group scheduling through `sched_group_set_idle()` and sched_ext through `scx_group_set_idle()` on success.
- `cpu_weight_read_u64()` / `cpu_weight_write_u64()` expose cgroup v2 `cpu.weight`, translating between cgroup weight scale and scheduler load weights.
- `cpu_weight_nice_read_s64()` / `cpu_weight_nice_write_s64()` expose `cpu.weight.nice`, mapping to the nearest nice value using `sched_prio_to_weight[]`.
- `cpu_legacy_files[]` registers legacy CPU controller files such as `shares`, `idle`, `cfs_period_us`, `cfs_quota_us`, `cfs_burst_us`, `stat`, `stat.local`, and utilization clamp files when configured.
- `cpu_files[]` registers cgroup v2 files such as `weight`, `weight.nice`, `idle`, `max`, `max.burst`, and utilization clamp files when configured.
- `cpu_extra_stat_show()` and `cpu_local_stat_show()` provide cgroup v2 extra and local stat callbacks for `cpu_cgrp_subsys`.
- `cpu_cgrp_subsys` wires scheduler cgroup lifecycle callbacks, attach hooks, stats callbacks, legacy files, default hierarchy files, early initialization, and threaded-cgroup support.

### Debug, Weight Tables, and Trace Wrapper

- `dump_cpu_task(int cpu)` dumps the current task for a CPU. In hard IRQ context on the local CPU, it prefers register dumping through `get_irq_regs()` and `show_regs()`. Otherwise it tries `trigger_single_cpu_backtrace(cpu)` and falls back to `sched_show_task(cpu_curr(cpu))`.
- `sched_prio_to_weight[40]` maps nice levels -20 through +19 to scheduler load weights.
- `sched_prio_to_wmult[40]` stores precomputed inverse weights used to avoid repeated division.
- `call_trace_sched_update_nr_running(struct rq *rq, int count)` calls the exported tracepoint wrapper `trace_sched_update_nr_running_tp()`.

### MM CID APIs

Under `CONFIG_SCHED_MM_CID`, this chunk implements process-wide concurrency identifier management for rseq `mm_cid`.

- `__mm_update_max_cids()` calculates `max_cids = min(opt_cids + opt_cids / 4, num_possible_cpus())`, where `opt_cids = min(nr_cpus_allowed, users)`.
- `mm_cid_calc_pcpu_thrs()` calculates the threshold for switching back from per-CPU ownership to per-task ownership.
- `mm_update_max_cids()` updates `max_cids`, clears deferred-update state, decides whether owner mode must switch, flips `MM_CID_ONCPU` and `MM_CID_TRANSIT` when needed, and publishes the transition with `smp_mb()`.
- `mm_update_cpus_allowed()` grows the per-mm allowed CPU superset after affinity changes, updates max CID constraints, and queues deferred work when a wider affinity mask should force a switch back to per-task mode.
- `mm_cid_complete_transit()` publishes transition completion after fixups with a memory barrier.
- `mm_cid_transit_to_task()` and `mm_cid_transit_to_cpu()` mark task or CPU CID ownership as temporary by setting `MM_CID_TRANSIT`.
- `mm_cid_fixup_cpus_to_tasks()` walks possible CPUs under each CPU runqueue lock and converts/drops CPU-owned CIDs during a switch to task ownership.
- `mm_cid_fixup_task_to_cpu()` and `mm_cid_fixup_tasks_to_cpus()` convert or drop task-owned CIDs during a switch to CPU ownership.
- `sched_mm_cid_add_user()` activates a task's MM CID state, links it into `mm->mm_cid.user_list`, increments `users`, and requests a mode check.
- `sched_mm_cid_fork()` is the fork/reactivation entry point. It handles first-user allocation, normal per-task allocation, and both directions of mode transition.
- `sched_mm_cid_remove_user()` deactivates a task, clears a transition bit, drops its CID, removes it from the user list, decrements `users`, and requests a mode check.
- `__sched_mm_cid_exit()` performs the shared non-last-user exit bookkeeping and validates that the resulting transition is a switch back to task ownership in the current mm.
- `sched_mm_cid_exit()` is the public exit/deactivation entry point. It serializes with `mm_cid.mutex`, handles last-user and non-last-user cases, runs fixups when needed, and synchronizes pending irq/work items when the last user exits.
- `sched_mm_cid_before_execve()` deactivates MM CID allocation across exec.
- `sched_mm_cid_after_execve()` reactivates MM CID allocation after exec if the task has an mm.
- `mm_cid_work_fn()` handles deferred affinity-triggered switches in process context.
- `mm_cid_irq_work()` bridges from IRQ work to regular work because work scheduling cannot be done while holding `mm_cid.lock`.
- `mm_init_cid()` initializes all per-mm CID state, locks, work items, user list, allowed-CPU mask, and CID bitmap.

When `CONFIG_SCHED_MM_CID` is disabled, this chunk provides empty stubs for `mm_update_cpus_allowed()` and `sched_mm_cid_fork()`.

### Scheduler Change APIs

- `sched_change_begin(struct task_struct *p, unsigned int flags)` records a per-CPU `sched_change_ctx`, updates the runqueue clock if needed, invokes class `switching_from` / `switched_from` callbacks for class changes, captures queued/running state, optionally captures old priority, dequeues the task, and removes it as current if needed.
- `sched_change_end(struct sched_change_ctx *ctx)` restores a task after its scheduling properties have been changed, invokes class `switching_to` / `switched_to`, re-enqueues or sets it as current, calls `prio_changed()` for non-class changes, and handles rescheduling/preemption consequences for class promotions or degradations.

## Control Flow

### CFS Bandwidth Feasibility

`tg_set_cfs_bandwidth()` from the preceding chunk calls `__cfs_schedulable()`, which converts finite period/quota from nanoseconds to microseconds and walks the full task-group tree. `tg_cfs_schedulable_down()` computes each group's normalized quota. Root groups are treated as unlimited. For non-root groups, the visitor compares the group quota with its parent's `hierarchical_quota`:

- On cgroup v2, unlimited children inherit the parent quota, and finite children are clamped by finite parents.
- On cgroup v1, unlimited children inherit the parent quota, but finite children exceeding a finite parent cause `-EINVAL`.

The final per-group `hierarchical_quota` is then available to scheduler paths that need to know whether a task is constrained by its own group or an ancestor.

### Bandwidth Cgroup File Writes

Each bandwidth write path reads the currently configured companion fields, substitutes only the user-written field, and calls `tg_set_bandwidth()`. `tg_set_bandwidth()` rejects invalid values before mutating CFS or sched_ext state. When CFS bandwidth is configured, `tg_set_cfs_bandwidth()` is called first; sched_ext is updated only if the CFS update succeeds or if CFS bandwidth support is absent.

For cgroup v2 `cpu.max`, `cpu_max_write()` first preserves the current burst value, parses quota and optionally period, then delegates to the same setter. It returns either an error or the original byte count.

### Cgroup Registration

Compile-time feature blocks populate `cpu_legacy_files[]`, `rt_group_files[]`, and `cpu_files[]`. `cpu_cgrp_subsys` then exposes these arrays to the cgroup core. RT legacy files are added later by `cpu_rt_group_init()` because they depend on the runtime `rt_group_sched` static key.

### MM CID Mode Switching

The MM CID code uses two ownership modes:

- Per-task ownership, with CIDs stored in `task_struct::mm_cid.cid`.
- Per-CPU ownership, with CIDs stored in `mm->mm_cid.pcpu[cpu].cid` and tagged with `MM_CID_ONCPU`.

Mode switches are two-phase. `mm_update_max_cids()` flips `MM_CID_ONCPU` and sets `MM_CID_TRANSIT`, then a fixup pass walks either tasks or CPUs to convert/drop stale ownership. `mm_cid_complete_transit()` clears the transition bit only after fixups are complete.

Fork increases `mm_cid.users` and may switch to per-CPU ownership if users exceed `max_cids`. Exit decreases users and may switch back to task ownership if users drops below `pcpu_thrs`. Affinity changes only grow the per-mm CPU superset and may queue deferred work to switch back to task ownership.

### Scheduler Property Changes

The `sched_change` flow is:

1. Caller holds the relevant runqueue lock.
2. `sched_change_begin()` snapshots task state and removes the task from class/runqueue visibility.
3. Caller mutates scheduling policy, priority, class, uclamp, deadline, or related fields.
4. `sched_change_end()` restores queued/current state and notifies the old or new class as required.

This gives policy-changing code a common way to make the scheduler temporarily unaware of the task while mutable fields are inconsistent.

## State and Data Mutations

- `cfs_bandwidth.hierarchical_quota` is recomputed for each task group during bandwidth feasibility walks.
- CFS bandwidth stats are read from `struct cfs_bandwidth`; local throttled time is summed from per-CPU `cfs_rq` state.
- Bandwidth writes may mutate CFS bandwidth state in the preceding `tg_set_cfs_bandwidth()` implementation and sched_ext state via `scx_group_set_bandwidth()`.
- Idle and weight writes mutate fair group scheduling state and sched_ext state on success.
- `cpu_cgrp_subsys` registers callback pointers and file tables that the cgroup core uses after scheduler initialization.
- `sched_prio_to_weight[]` and `sched_prio_to_wmult[]` are global constant tables used by nice/weight calculations across scheduler code.
- MM CID state mutates:
  - `mm->mm_cid.max_cids`
  - `mm->mm_cid.mode`
  - `mm->mm_cid.nr_cpus_allowed`
  - `mm->mm_cid.users`
  - `mm->mm_cid.pcpu_thrs`
  - `mm->mm_cid.update_deferred`
  - `mm->mm_cid.user_list`
  - `mm->mm_cid.pcpu[cpu].cid`
  - task-local `t->mm_cid.active`, `t->mm_cid.cid`, and list node state
  - the per-mm CID bitmap reached through `mm_cidmask(mm)`
- `sched_change_begin()` and `sched_change_end()` use a per-CPU `struct sched_change_ctx`; the context records task pointer, original scheduler class, flags, queued/running state, and old priority.
- `sched_change_end()` may update `rq->next_class` after class promotion and may call `resched_curr()` after class degradation.

## Dependencies

### Local and Prior-Chunk Dependencies

- `tg_get_cfs_period()`, `tg_get_cfs_quota()`, `tg_get_cfs_burst()`, and `tg_set_cfs_bandwidth()` are defined immediately before or at the boundary of this chunk.
- `to_ratio()`, `RUNTIME_INF`, CFS bandwidth structures, and `MAX_BW` are defined outside this range.
- `cpu_shares_read_u64()`, `cpu_shares_write_u64()`, `tg_weight()`, utilization-clamp cgroup handlers, and cgroup lifecycle callbacks are defined earlier in `core.c`.
- `walk_tg_tree()` and `tg_nop()` are declared/defined earlier in scheduler headers/core.
- `root_task_group` is declared earlier in this file.

### Cross-File Dependencies

- Cgroup APIs: `struct cftype`, `struct cgroup_subsys`, `seq_css()`, `of_css()`, `cgroup_subsys_on_dfl()`, and `cgroup_add_legacy_cftypes()`.
- Fair scheduler group APIs: `sched_group_set_shares()` and `sched_group_set_idle()` in fair scheduler code.
- RT group APIs: `sched_group_set_rt_runtime()`, `sched_group_rt_runtime()`, `sched_group_set_rt_period()`, and `sched_group_rt_period()` in RT scheduler code.
- sched_ext APIs: `scx_group_set_weight()`, `scx_group_set_idle()`, and `scx_group_set_bandwidth()`.
- RSEQ/MM CID helper definitions from scheduler headers: `MM_CID_UNSET`, `MM_CID_ONCPU`, `MM_CID_TRANSIT`, `cid_on_cpu()`, `cid_on_task()`, `cid_in_transit()`, `cid_to_cpu_cid()`, `cpu_cid_to_cid()`, `cid_to_transit_cid()`, `cid_from_transit_cid()`, `mm_get_cid()`, `mm_unset_cid_on_task()`, and `mm_drop_cid_on_cpu()`.
- `mm_cpus_allowed()` and `mm_cidmask()` are provided by mm type helpers.
- `rseq_sched_set_ids_changed()` and `task_mm_cid()` connect this CID state to user-visible rseq state.
- `sched_change_begin()` / `sched_change_end()` depend on scheduler class callbacks including `switching_from`, `switched_from`, `switching_to`, `switched_to`, `get_prio`, `prio_changed`, and `wakeup_preempt`.
- Runqueue helpers used by scheduler change flow include `task_rq()`, `update_rq_clock()`, `task_on_rq_queued()`, `task_current_donor()`, `dequeue_task()`, `put_prev_task()`, `enqueue_task()`, `set_next_task()`, `sched_class_above()`, and `resched_curr()`.

## Risks and Edge Cases

- The line range begins in the middle of `tg_get_cfs_burst()`, so a merged report must include the preceding getter context to avoid presenting line 9877 as a standalone function body.
- CFS bandwidth feasibility intentionally differs between cgroup v1 and v2. Treating the v2 clamping behavior as equivalent to v1 rejection would change user-visible cgroup semantics.
- `cpu_cfs_stat_show()` reads aggregate CFS bandwidth counters without taking the CFS bandwidth lock in this chunk. These stats should be treated as diagnostic snapshots, not fully serialized accounting records.
- `throttled_time_self()` uses `READ_ONCE()` per CPU but does not lock each runqueue. It avoids torn/compiler-optimized reads, but it can still report a concurrently changing total.
- `tg_set_bandwidth()` relies on validation before converting microseconds to nanoseconds. Any future caller that bypasses it and writes CFS/sched_ext bandwidth directly would need to duplicate overflow and bound checks.
- Negative legacy quota values are accepted as unlimited because `cpu_quota_write_s64()` maps any `quota_us < 0` to `RUNTIME_INF`. That is intentional legacy ABI behavior.
- `cpu_period_quota_parse()` allows `cpu.max` writes that omit the period; the caller must initialize `*period_us_p` with the current period before parsing, which `cpu_max_write()` does.
- `cpu_weight_nice_read_s64()` selects the closest nice value by walking `sched_prio_to_weight[]` until the delta stops decreasing. The table's monotonic order is a functional dependency.
- `cpu_weight_nice_write_s64()` uses `array_index_nospec()` after bounds checks; removing either part would weaken the speculative-safety pattern.
- MM CID mode switching depends on strict locking and memory ordering. `mm_update_max_cids()` and `mm_cid_complete_transit()` use barriers to order mode visibility against runqueue-lock-protected fixups.
- `mm_get_cid()` spins until a CID is available. Correctness depends on transition fixups and CID drops making progress; broken fixup locking could turn contention into a live lock.
- `mm_update_cpus_allowed()` only grows the per-mm CPU mask. A later affinity shrink does not reduce `nr_cpus_allowed`, so max/threshold calculations are conservative after historical wider affinity.
- Remote access to per-CPU CID storage is guarded by the target CPU's runqueue lock in the fixup paths. Bypassing that lock would race with schedule-in/schedule-out CID handoff.
- Deferred affinity work is split between IRQ work and normal work because `mm_cid.lock` can nest under `rq->lock`. Calling `schedule_work()` directly from that locked path risks lock inversion through wakeup paths.
- `sched_mm_cid_exit()` synchronizes pending work only for the last MM CID user. Non-last-user paths rely on the mutex/lock/fixup protocol instead.
- `sched_change_ctx` is per-CPU storage. Nested `sched_change_begin()` calls on the same CPU would overwrite the active context; callers must use the guard pattern non-recursively.
- `sched_change_begin()` requires the runqueue lock to be held and assumes the task's runqueue remains the one being manipulated across the begin/end sequence.
- Class changes require matched `DEQUEUE_CLASS` / `ENQUEUE_CLASS` flag semantics. `sched_change_end()` warns if the class changed without the class flag.

## Unresolved Cross-Chunk References

- The complete implementation of `tg_set_cfs_bandwidth()` and the CFS bandwidth getter trio begins before this chunk and should be covered by the adjacent prior chunk.
- The cgroup task-group lifecycle functions assigned into `cpu_cgrp_subsys` are defined earlier in `core.c` and are not re-described here beyond their callback roles.
- Utilization clamp cgroup handlers referenced from `cpu_legacy_files[]` and `cpu_files[]` are defined earlier in `core.c`.
- Fair, RT, and sched_ext group update implementations are outside this chunk and determine the side effects after the cgroup handlers call them.
- MM CID schedule-in/schedule-out fast paths are inline in `kernel/sched/sched.h`, not in this chunk. This chunk implements transitions and lifecycle management that those fast paths consume.
- External call sites for MM CID lifecycle include fork, exit, exec, rseq user updates, and affinity changes outside this line range.
- `sched_change_begin()` / `sched_change_end()` are consumed by scheduler syscall code and sched_ext paths outside this chunk; this chunk defines the mechanism, not every property mutation performed between begin and end.

