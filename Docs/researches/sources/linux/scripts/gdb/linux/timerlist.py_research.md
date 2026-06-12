# Research: sources/linux/scripts/gdb/linux/timerlist.py

## Purpose
`timerlist.py` implements `lx-timerlist`, a GDB equivalent of `/proc/timer_list` for hrtimer bases, active timers, and tick devices.

## Important APIs/Data Structures
It caches `struct timerqueue_node` and `struct hrtimer`. Helper functions include `ktime_get()`, `print_timer()`, `print_active_timers()`, `print_base()`, `print_cpu()`, `print_tickdevice()`, and `pr_cpumask()`.

## Control Flow
`LxTimerList.invoke()` reads `hrtimer_bases` and `HRTIMER_MAX_CLOCK_BASES`, prints current monotonic base time, walks online CPUs, prints every clock base and active timer tree, then optionally prints broadcast and per-CPU clockevent devices. Active timer traversal starts at the timerqueue leftmost rb node and advances with `rbtree.rb_next()`.

## Dependencies
The module depends on `linux.constants`, `linux.cpus`, `linux.rbtree`, and `linux.utils`. It reads kernel globals such as `timekeeper_data`, `jiffies_64`, `tick_cpu_sched`, `tick_broadcast_device`, and `tick_cpu_device`.

## Integration Points
It combines per-CPU helpers, rbtree traversal, cpumask memory reads, and timerqueue container conversions to expose a high-level diagnostic command.

## Risks
Current time is approximate because hardware timer deltas are not sampled. Config-dependent sections require high-res timers, tick oneshot, and generic clockevent symbols. `pr_cpumask()` builds a string from a Python list representation, which may not format exactly like procfs.

## Test/Build Signals
Compare `lx-timerlist` output with `/proc/timer_list` on a live debug target where available. Validate timer counts, CPU coverage, tick-device names, and behavior on kernels without high-res or broadcast clockevent support.
