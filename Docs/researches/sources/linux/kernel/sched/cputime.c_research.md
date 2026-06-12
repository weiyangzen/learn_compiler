# Research: sources/linux/kernel/sched/cputime.c

## Purpose
`cputime.c` implements scheduler CPU time accounting. It charges user, system, guest, IRQ, softirq, steal, idle, force-idle, task, thread-group, and per-CPU cpustat time across tick-based, native virtual, and generic virtual accounting modes.

## Important APIs/Data Structures
- `cpu_irqtime` and `sched_clock_irqtime` track optional IRQ/softirq time accounting.
- Public charging helpers include `account_user_time()`, `account_guest_time()`, `account_system_time()`, `account_system_index_time()`, `account_steal_time()`, and `account_idle_time()`.
- `thread_group_cputime()`, `task_cputime_adjusted()`, and `thread_group_cputime_adjusted()` provide task and group snapshots.
- Tick paths include `account_process_tick()` and `account_idle_ticks()` when native virtual accounting is not used.
- Generic virtual accounting APIs include `vtime_user_enter/exit()`, `vtime_guest_enter/exit()`, `vtime_account_kernel()`, `vtime_task_switch_generic()`, `task_gtime()`, and `task_cputime()`.
- Cpustat readers include `kcpustat_field()` and `kcpustat_cpu_fetch()` under `CONFIG_VIRT_CPU_ACCOUNTING_GEN`.

## Control Flow
Basic accounting functions update task fields (`utime`, `stime`, `gtime`), task group aggregates, and per-CPU `kernel_cpustat` buckets. `account_system_time()` routes time to guest, IRQ, softirq, or system based on `PF_VCPU`, hardirq offset, and softirq context. Idle charging splits time between idle and iowait depending on `rq->nr_iowait`. Optional paravirt steal and IRQ accounting subtract non-task time before a tick is charged to user, system, or idle.

With tick accounting, timer ticks call `account_process_tick()` or `account_idle_ticks()`, which account steal/IRQ time first, then charge the remaining tick to the current task or idle. `cputime_adjust()` reconciles tick-based user/system samples against CFS `sum_exec_runtime` while preserving monotonic adjusted values.

With generic vtime accounting, state transitions at user, guest, kernel, idle, and task switch boundaries accumulate elapsed `sched_clock()` deltas in `struct vtime`. When enough time has accumulated, it is flushed into normal accounting buckets. Readers use seqcounts to include pending nohz vtime deltas in task and cpustat snapshots, retrying when a task is in an unsafe transition state.

## Dependencies
This file depends on scheduler clocks, rq state, task and signal cputime fields, cgroup accounting hooks, process accounting, taskstats, IRQ/preempt state, paravirt steal-clock hooks, seqcount synchronization, per-CPU `kernel_cpustat`, `CONFIG_IRQ_TIME_ACCOUNTING`, `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`, `CONFIG_VIRT_CPU_ACCOUNTING_GEN`, `CONFIG_PARAVIRT`, and optional `CONFIG_SCHED_CORE`.

## Integration Points
- Called from scheduler ticks, context-switch vtime hooks, syscall/user/guest entry-exit paths, IRQ entry-exit paths, and process accounting readers.
- Feeds cgroup and cpuacct accounting via `cgroup_account_cputime_field()`.
- Provides exported adjusted cputime and cpustat APIs used by procfs, taskstats, load reporting, and modules.
- Core scheduling force-idle accounting from `core_sched.c` charges `CPUTIME_FORCEIDLE` here.

## Risks
Accounting paths run in low-level contexts with interrupts disabled or rq locks held, so sleeping or heavy locking is unsafe. Generic vtime readers must handle races with context switches without returning negative or double-counted deltas. Tick-based adjustment must preserve monotonic user/system values even when raw tick samples are sparse or reordered. IRQ time accounting is deliberately approximate when another CPU reads a CPU's IRQ time through rq clock updates. Paravirt steal accounting can consume more elapsed time than a caller expects because lost guest ticks are not redelivered.

## Test/Build Signals
Build coverage should include native vtime, generic vtime, IRQ time accounting, paravirt steal clock, 32-bit and 64-bit runtime reads, and SCHED_CORE force-idle builds. Runtime tests should compare `/proc/stat`, per-task `/proc/<pid>/stat`, taskstats, cgroup cpuacct, guest time, iowait/idle split, IRQ/softirq workloads, nohz_full vtime snapshots, and monotonic adjusted cputime under concurrent readers.
