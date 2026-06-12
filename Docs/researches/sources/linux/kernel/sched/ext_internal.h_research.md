# Research: sources/linux/kernel/sched/ext_internal.h

## Purpose

`ext_internal.h` is the central sched-ext internal contract header. It defines constants, flags, operation arguments, the `struct sched_ext_ops` BPF scheduler ABI, scheduler instance state, event counters, dispatch-buffer structures, task ownership states, and small helper functions used by sched-ext implementation files.

## Important APIs/Data Structures

- Indexing macros: `SCX_OP_IDX()` and `SCX_MOFF_IDX()` compute operation-table indexes from `struct sched_ext_ops` layout.
- Constants in `enum scx_consts` define dispatch limits, watchdog bounds, exit buffer lengths, CPU performance scale, task iteration batching, bypass load-balancing defaults, reenqueue repeat limits, and sub-scheduler depth.
- Exit model: `enum scx_exit_kind`, `enum scx_exit_code`, `enum scx_exit_flags`, and `struct scx_exit_info`.
- Scheduler flags: `enum scx_ops_flags`, including built-in idle control, enqueue behavior, partial switching, queued wakeup, per-node idle tracking, immediate enqueue semantics, and internal `SCX_OPS_HAS_CPU_PREEMPT`.
- Operation argument containers: task init/exit, cgroup init, CPU acquire/release, dump context, and sub-scheduler attach/detach arguments.
- `struct sched_ext_ops`: the BPF scheduler operation table and data fields.
- Scheduler state: `struct scx_sched`, `struct scx_sched_pcpu`, `struct scx_sched_pnode`, `struct scx_dsp_ctx`, `struct scx_dsp_buf_ent`, and `struct scx_event_stats`.
- Flags and enums for wake, enqueue, dequeue, reenqueue, idle CPU picking, CPU kicking, task-group state, enable state, and task ownership state.
- Helpers: `scx_locked_rq()`, `scx_bypassing()`, `scx_task_sched()`, `scx_task_sched_rcu()`, `scx_task_on_sched()`, and `scx_prog_sched()`.

## Control Flow

The header defines the order and semantics of sched-ext operations. Wakeup may call `select_cpu()`, direct DSQ insertion from `select_cpu()` can skip `enqueue()`, and an idle selected CPU may be kicked. Runnable tasks enter `enqueue()` unless directly inserted or covered by bypass behaviors. CPUs call `dispatch()` when local DSQs are empty. Task state notifications flow through `runnable()`, `running()`, `stopping()`, and `quiescent()`, but these notification callbacks are intentionally not one-to-one with enqueue/dequeue.

CPU availability flows through `cpu_acquire()` and `cpu_release()`, hotplug through `cpu_online()` and `cpu_offline()`, scheduler lifecycle through `init()` and `exit()`, and task lifecycle through `init_task()`, `enable()`, `disable()`, and `exit_task()`. Optional cgroup callbacks initialize, exit, move, cancel, and update cgroup scheduling properties when group scheduling is enabled.

Internally, `struct scx_sched` carries the loaded operation table, per-node global DSQs, per-CPU state, bypass state, watchdog timeout, exit information, helper work items, and optional sub-scheduler tree metadata. Task ownership is modeled by `SCX_OPSS_NONE`, `SCX_OPSS_QUEUEING`, `SCX_OPSS_QUEUED`, and `SCX_OPSS_DISPATCHING`; QSEQ bits distinguish queue generations so stale dispatches can be ignored after dequeue/requeue races.

## Dependencies

This header depends on scheduler core structures, BPF struct_ops and program auxiliary metadata, RCU, runqueue locking, cgroup support when enabled, rhashtable dispatch queue storage, kobjects, kthread work, irq work, timers, cpumasks, and kernel configuration switches such as `CONFIG_EXT_GROUP_SCHED` and `CONFIG_EXT_SUB_SCHED`. It references `scx_root` as the RCU-protected root scheduler instance and `scx_locked_rq_state` as per-CPU rq-lock context.

## Integration Points

`struct sched_ext_ops` is the main integration point between kernel sched-ext core and BPF schedulers. Operation flags coordinate behavior with idle selection, enqueue bypasses, queued wakeups, migration-disabled tasks, partial switching, and cgroup handling. Event counters in `struct scx_event_stats` give implementation and diagnostic code a shared vocabulary for fallback, bypass, reenqueue, and invalid-insert events. The `scx_prog_sched()` helper maps BPF kfunc calls back to the associated scheduler instance, supporting both normal root scheduling and optional sub-scheduler association.

## Risks

The operation table layout is significant because op indexes are computed from offsets; inserting fields in the wrong region would break operation indexing. `SCX_OPS_ALL_FLAGS` intentionally excludes internal high bits, so flag validation must preserve that boundary. Task ownership state transitions rely on release/acquire ordering and QSEQ generation bits; weakening those rules risks races between dispatch, dequeue, and remote migration. Sub-scheduler support changes scheduler lookup semantics, and unassociated program compatibility can only safely fall back when root scheduler conditions allow it. Many callbacks may run in constrained scheduler contexts, so blocking, locking, or CPU-affinity assumptions must follow the documented callback contract.

## Test/Build Signals

Build coverage should include configurations with and without group scheduling, sub-schedulers, core scheduling users, and BPF struct_ops support. ABI-sensitive checks should cover `struct sched_ext_ops` operation ordering, valid flag masks, BTF-visible argument structures, and data fields after operation callbacks. Runtime signals include correct callback sequencing across wakeup, enqueue, dispatch, tick, yield, task lifecycle, CPU hotplug, cgroup operations, scheduler enable/disable, bypass activation, watchdog exit paths, event counter updates, and task ownership transitions under dispatch/dequeue races.
