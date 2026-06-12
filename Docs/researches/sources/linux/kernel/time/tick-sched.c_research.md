# Research: sources/linux/kernel/time/tick-sched.c

## Purpose
This file implements dynamic tick and scheduler tick emulation for low-resolution NO_HZ, high-resolution timers, idle tick stopping, full-dynticks dependency tracking, jiffies catch-up, idle/iowait accounting, and tick-mode change notification. It is the central policy layer deciding when the periodic scheduler tick can be stopped and when it must be restarted.

## Important APIs/data structures
The central state is per-CPU `struct tick_sched` from `tick-sched.h`, stored in `tick_cpu_sched`. Important APIs include `tick_get_tick_sched()`, `run`-path handlers such as `tick_irq_enter()`, idle APIs `tick_nohz_idle_enter()`, `tick_nohz_idle_stop_tick()`, `tick_nohz_idle_exit()`, `tick_nohz_idle_restart_tick()`, query APIs `tick_nohz_tick_stopped()`, `tick_nohz_get_next_hrtimer()`, `tick_nohz_get_sleep_length()`, `get_cpu_idle_time_us()`, `get_cpu_iowait_time_us()`, full-dynticks dependency APIs `tick_nohz_dep_set*()`/`tick_nohz_dep_clear*()`, initialization APIs `tick_nohz_full_setup()`, `tick_nohz_init()`, `tick_setup_sched_timer()`, and notification APIs `tick_clock_notify()`, `tick_oneshot_notify()`, `tick_check_oneshot_change()`.

## Control flow
The sched tick is emulated by a per-CPU hrtimer whose callback `tick_nohz_handler()` updates jiffies, runs process accounting when IRQ regs exist, and either restarts for the next tick or stops when dynticks state says so. Jiffies updates use `tick_do_update_jiffies64()` with lockless quick checks and locked catch-up for long idle sleeps. Idle entry marks idle state and begins sleep accounting. Before deep idle, `tick_nohz_get_sleep_length()` or `tick_nohz_idle_stop_tick()` computes the next timer event, considers RCU/arch/irq_work/softirq needs, marks timer bases idle, hands off timekeeping duty if needed, and programs or stops the tick. IRQ entry/exit update stale jiffies and reevaluate full-dynticks dependencies. Idle exit stops sleep accounting, restarts or updates the tick, and accounts missed idle ticks. Full-dynticks CPUs use global, per-CPU, per-task, and per-signal dependency masks; setting a dependency kicks affected CPUs through irq_work so they can restart the tick.

## Dependencies
This file depends on hrtimers, clockevents programming, timer wheel next-event queries, jiffies/timekeeping internals, RCU idle needs, irq_work, softirq state, scheduler accounting, load average NO_HZ hooks, vmstat quieting, context tracking, CPU hotplug, cpumasks, tracing, and POSIX timer dependency integration.

## Integration points
`tick-common.c` initializes NO_HZ and delegates sched timer setup. `tick-oneshot.c` provides event programming and oneshot switching. `tick-broadcast.c` integrates IRQ-entry broadcast restoration and deep-idle wakeups. `posix-cpu-timers.c` sets task or signal tick dependencies so CPU timers keep elapsing on full-dynticks CPUs. The timer wheel uses `timer_base_try_to_set_idle()` and `timer_clear_idle()` to coordinate remote timer enqueue behavior while a CPU tick is stopped.

## Risks
Stopping the tick is correctness-sensitive: stale jiffies, missed timer wheel events, pending softirqs, RCU needs, or timekeeping CPU handoff mistakes can hang time or delay callbacks. Full-dynticks dependency masks must kick CPUs reliably when tasks, signals, perf, scheduler, RCU, or clock instability require the tick. Timer idle marking must be coordinated with next-event computation to avoid sleeping past a newly queued timer. PREEMPT_RT and hotplug paths add races around softirq handling and parked ksoftirqd.

## Test/build signals
Signals include NO_HZ idle and NO_HZ_FULL boot tests, full-dynticks workloads with POSIX CPU timers/perf/RCU dependencies, CPU idle residency with correct wake deadlines, timer wheel stress with remote enqueues, CPU hotplug, hrtimer high-resolution mode, suspend/resume, and warnings such as `NOHZ tick-stop error`.
