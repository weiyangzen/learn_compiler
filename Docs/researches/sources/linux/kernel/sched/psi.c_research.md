# Research: sources/linux/kernel/sched/psi.c

## Purpose

This file implements Pressure Stall Information (PSI) for CPU, memory, IO, and optionally IRQ pressure. It tracks per-task stall state on scheduler events, aggregates per-CPU stall time into system and cgroup pressure metrics, exposes `/proc/pressure/*`, and supports pollable threshold triggers.

## Important APIs/Data Structures

- `psi_disabled` and `psi_cgroups_enabled` are static keys controlling global and cgroup PSI.
- `struct psi_group psi_system` is the system-level PSI group with per-CPU `struct psi_group_cpu` storage.
- Per-CPU `psi_seq` seqcounts protect lockless sampling of PSI CPU state.
- `group_init()` initializes averages, trigger lists, delayed work, real-time poll state, timers, and wait queues.
- `test_states()` derives SOME, FULL, and NONIDLE state bits from task counters and `PSI_ONCPU`.
- `collect_percpu_times()`, `update_averages()`, and `psi_avgs_work()` maintain cumulative totals and 10/60/300 second averages.
- `psi_group_change()`, `psi_task_change()`, and `psi_task_switch()` are scheduler hot-path state update hooks.
- `psi_memstall_enter()` and `psi_memstall_leave()` mark explicit memory stall sections.
- Cgroup hooks include `psi_cgroup_alloc()`, `psi_cgroup_free()`, `cgroup_move_task()`, and `psi_cgroup_restart()`.
- Userspace APIs include `psi_show()`, `psi_trigger_create()`, `psi_trigger_destroy()`, `psi_trigger_poll()`, and proc file operations.

## Control Flow

`psi_init()` honors the `psi=` boot parameter, disables static keys if needed, initializes the sampling period, and initializes the system PSI group. Scheduler state changes call `psi_task_change()` or `psi_task_switch()` with runqueue locking held. Those functions update task `psi_flags`, enter a per-CPU seqcount write section, timestamp with `cpu_clock()`, and propagate changes through the task's PSI group and ancestors.

`psi_group_change()` updates per-CPU task counters, derives the new pressure state mask, records elapsed time in the old active states, stores the new mask, and schedules average or real-time poll work when necessary. Average work periodically calls `collect_percpu_times()`, updates triggers, and feeds decaying averages. Real-time polling starts when privileged triggers exist and state changes occur; `psi_rtpoll_worker()` wakes through a timer, collects PSI_POLL samples, updates trigger windows, and keeps polling active while monitored states change.

Users reading `/proc/pressure/io`, `memory`, `cpu`, or `irq` call `psi_show()`, which refreshes averages and prints `some` and `full` lines with averages and cumulative totals. Writing a trigger creates a single trigger per file descriptor. Polling observes `EPOLLPRI` when window growth exceeds the configured threshold.

## Dependencies

The file includes `linux/sched/clock.h`, `linux/workqueue.h`, `linux/psi.h`, and `sched.h`. It depends on scheduler runqueue locks and task switch hooks, cgroups, procfs, kernfs, kthreads, timers, workqueues, seqcount, RCU, wait queues, capabilities, IRQ time accounting, fixed-point load helpers, and task flags such as `in_memstall` and `in_iowait`.

## Integration Points

Scheduler enqueue/dequeue/switch paths feed task state changes into PSI. Memory reclaim and refault paths use exported memstall enter/leave helpers. Cgroup creation, deletion, and task movement allocate PSI groups and move task pressure state between hierarchies. Procfs exposes system pressure files, while cgroup files can use the same trigger creation and polling helpers. IRQ accounting can add `PSI_IRQ_FULL` time when enabled.

## Risks

This is a scheduler hot path, so locking and aggregation overhead are critical. State counter underflow or inconsistent task flags are detected once through deferred error logging and `psi_bug`. Lockless sampling relies on per-CPU seqcounts and u32 time buckets, so sampling frequency must keep deltas bounded. Trigger destruction coordinates RCU, timers, and kthread shutdown; mistakes can leave trigger leaks or use-after-free. Cgroup task movement must use `psi_flags` rather than transient scheduling state because it can race with deferred switch updates.

## Test/Build Signals

Build signals include `CONFIG_PSI_DEFAULT_DISABLED`, cgroup support, procfs, and `CONFIG_IRQ_TIME_ACCOUNTING`. Runtime validation includes booting with `psi=0/1`, reading `/proc/pressure/*`, creating and polling triggers with privileged and unprivileged window constraints, moving stalled and running tasks across cgroups, stressing memstall enter/leave nesting, enabling/disabling cgroup PSI, and verifying no task-state underflow warnings under scheduler stress.
