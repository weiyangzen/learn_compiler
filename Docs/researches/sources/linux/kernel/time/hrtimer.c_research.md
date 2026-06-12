# Research: sources/linux/kernel/time/hrtimer.c

## Purpose
`hrtimer.c` implements high-resolution kernel timers, including per-CPU timer bases, timer enqueue/dequeue/restart/cancel APIs, hardirq and softirq expiry paths, nanosleep support, clock-change reprogramming, CPU hotplug migration, and high-resolution mode activation.

## Important APIs/Data Structures
The primary state is per-CPU `struct hrtimer_cpu_base hrtimer_bases`, containing hard and soft clock bases for monotonic, realtime, boottime, and TAI clocks. Each `struct hrtimer_clock_base` owns a linked timerqueue and offset. Exported APIs include `ktime_add_safe()`, `destroy_hrtimer_on_stack()`, `hrtimer_forward()`, `hrtimer_start_range_ns()`, `hrtimer_try_to_cancel()`, `hrtimer_cancel()`, `__hrtimer_get_remaining()`, `hrtimer_cb_get_time()`, `hrtimer_setup()`, `hrtimer_setup_on_stack()`, `hrtimer_active()`, `hrtimer_sleeper_start_expires()`, `hrtimer_setup_sleeper_on_stack()`, and `nanosleep_copyout()`.

## Control Flow
`hrtimer_setup()` chooses a base from clock ID and mode, converting relative realtime timers to monotonic for POSIX compliance. `hrtimer_start_range_ns()` locks the current base, converts relative expiry to absolute time, applies low-resolution compensation, optionally migrates to a better CPU target, inserts or updates the timerqueue node, and reprograms the local clockevent when needed.

Expiry happens through `hrtimer_interrupt()` in high-resolution mode or `hrtimer_run_queues()` in periodic mode. Both update clock offsets, raise softirq for soft timers, run hard timers, and re-evaluate the next event. `__run_hrtimer()` removes a timer, marks it running, drops the CPU-base lock around the callback, then re-enqueues if the callback returns `HRTIMER_RESTART`.

Sleep support wraps an hrtimer in `struct hrtimer_sleeper`, schedules the current task, cancels on wake/signal, and populates restart-block state for interrupted relative nanosleeps.

## Dependencies
The file depends on per-CPU data, raw spinlocks, timerqueue linked nodes, tick/clockevent programming, scheduler wakeups, freezer and signal state, debugobjects, softirqs, CPU hotplug, PREEMPT_RT behavior, NOHZ timer migration, and syscall/uaccess helpers.

## Integration Points
Clockevent code calls `hrtimer_interrupt()` for high-resolution expiries. Timekeeping calls `clock_was_set()`/`clock_was_set_delayed()` and resume hooks to reprogram bases after offset changes. POSIX timers, alarm timers, nanosleep syscalls, scheduler hrtick, timerfd, and CPU hotplug all depend on hrtimer behavior.

## Risks
Timer state is split between `timer->is_queued` and `base->running`; sequence barriers in `__run_hrtimer()` are required to avoid false inactive observations. Remote enqueue and CPU hotplug migration rely on migration bases and careful lock ordering. PREEMPT_RT changes soft/hard callback context and cancellation waiting. Reprogramming mistakes can cause missed deadlines, interrupt storms, or long hangs.

## Test/Build Signals
Build behavior varies with `CONFIG_HIGH_RES_TIMERS`, `CONFIG_SMP`, `CONFIG_NO_HZ_COMMON`, `CONFIG_PREEMPT_RT`, `CONFIG_TIME_LOW_RES`, `CONFIG_HOTPLUG_CPU`, `CONFIG_COMPAT_32BIT_TIME`, and deferred rearm support. Runtime signals include hrtimer tracepoints, nanosleep restart correctness, highres switch warnings, hang counters, CPU offline timer migration, and timerfd notifications after clock changes.
