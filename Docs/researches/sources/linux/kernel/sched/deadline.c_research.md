# Research: sources/linux/kernel/sched/deadline.c

## Purpose
`deadline.c` implements the SCHED_DEADLINE scheduling class using EDF plus CBS/GRUB-style bandwidth enforcement and reclaim. It manages deadline runqueues, runtime replenishment timers, admission control, deadline task migration, deadline servers for other classes, and the scheduler class callbacks.

## Important APIs/Data Structures
- Core entities are `struct sched_dl_entity`, `struct dl_rq`, `struct dl_bw`, `struct rq`, and `struct root_domain`.
- Runqueue ordering uses an rb-tree cached by earliest absolute deadline.
- Bandwidth helpers include `init_dl_bw()`, `sched_dl_global_validate()`, `sched_dl_do_global()`, `sched_dl_overflow()`, `dl_bw_alloc()`, `dl_bw_free()`, and `dl_bw_deactivate()`.
- Runtime/timer helpers include `replenish_dl_entity()`, `start_dl_timer()`, `dl_task_timer()`, `inactive_task_timer()`, and `update_curr_dl_se()`.
- Server APIs include `dl_server_start()`, `dl_server_stop()`, `dl_server_init()`, `sched_init_dl_servers()`, `dl_server_apply_params()`, `dl_server_update()`, and `dl_server_update_idle()`.
- The class is registered through `DEFINE_SCHED_CLASS(dl)` with enqueue, dequeue, pick, balance, migration, tick, and priority-change callbacks.
- Parameter APIs include `__setparam_dl()`, `__getparam_dl()`, `__checkparam_dl()`, `init_dl_entity()`, and `dl_param_changed()`.

## Control Flow
Admission control converts runtime/period pairs into fixed-point bandwidth ratios and checks root-domain capacity before accepting new or changed deadline reservations. Enqueue updates statistics, handles constrained-deadline wakeups, updates active/rq bandwidth, refreshes absolute deadline/runtime for wakeups or replenishments, and either arms a timer for throttled entities or inserts the entity into the deadline rb-tree. Dequeue removes the entity, updates bandwidth on migration/save, and may mark sleeping tasks non-contending so inactive timers can remove their running bandwidth at the 0-lag point.

`update_curr_dl()` charges executed time to the current deadline donor. Runtime consumption is frequency/capacity scaled unless the task uses reclaim, where GRUB computes a reclaimed delta from active, inactive, and extra bandwidth. When runtime is exhausted or a task yields, the entity is throttled, removed, optionally marked overrun, and a replenishment timer is started. Timer callbacks replenish throttled tasks, migrate them if their runqueue is offline, and requeue or reschedule as needed.

Balancing keeps pushable deadline tasks ordered by deadline, marks overloaded root-domain CPUs, pushes earlier-deadline tasks away from overloaded CPUs, and pulls work from overloaded CPUs when a CPU becomes eligible. CPU selection consults cpudl, affinity, deadline ordering, and capacity fit. The scheduler class callbacks wire this behavior into wakeup, tick, context-switch, priority-change, CPU hotplug, and cpuset paths.

Deadline servers reserve deadline bandwidth for fair and optional ext work. Server state transitions use the same entity/timer machinery but can defer activation until zero-laxity, consume budget while fair/ext work runs, stop when no server task is available, and expose parameter updates through debugfs in `debug.c`.

## Dependencies
The file depends on scheduler core internals, cpusets, root domains, `cpudl`, `cpupri`, hrtimers, rb-trees, rq locking, PELT load updates, schedstats, RT mutex priority inheritance, global RT bandwidth settings, sysctl, tracepoints, architecture frequency/CPU capacity scaling, housekeeping masks, CPU hotplug, and optional `CONFIG_SCHED_CLASS_EXT`, `CONFIG_SCHED_HRTICK`, `CONFIG_RT_GROUP_SCHED`, and `CONFIG_SCHED_CORE`.

## Integration Points
- User policy changes enter through sched_attr validation, admission control, and parameter set/get helpers.
- Root-domain bandwidth is shared with cpuset attach, CPU hotplug, global RT bandwidth sysctls, and sched-domain rebuilds.
- `cpudl` and `cpupri` are updated when deadline runqueue earliest deadlines change.
- RT mutex boosting can temporarily use deadline entities through `pi_se` handling.
- Fair and ext scheduler classes can be protected by deadline servers initialized and tuned here.
- Debug output and debugfs server controls are implemented in `debug.c` but call into this file's server APIs.

## Risks
This is latency and correctness critical: admission-control errors can overbook CPU capacity or reject valid reservations. Timer races with enqueue/dequeue, policy changes, CPU offline, and priority inheritance must avoid resurrecting stale tasks or losing replenishments. The active/non-contending bandwidth model depends on inactive timers and 0-lag timing; missed transitions distort GRUB reclaim and admission accounting. Migration across root domains must move both runqueue and root-domain bandwidth exactly once. Server defer-state transitions are complex and can starve fair/ext work or over-consume reserved runtime if state flags diverge.

## Test/Build Signals
Build coverage should include SCHED_DEADLINE with SMP, CPU hotplug, cpusets, RT mutexes, hrtick, RT group scheduling, SCHED_CORE, and SCHED_CLASS_EXT variants. Runtime tests should cover `sched_setattr()` validation and overflow failures, periodic and sporadic deadline tasks, constrained deadlines, runtime overrun signaling, yielding, PI boosting/deboosting, CPU affinity changes, cpuset moves, CPU offline migration, global RT bandwidth changes, deadline server enable/disable and parameter updates, and migration push/pull behavior under overloaded root domains.
