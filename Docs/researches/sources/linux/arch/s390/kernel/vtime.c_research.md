# Research: sources/linux/arch/s390/kernel/vtime.c

## Purpose
- Implements s390 virtual CPU time accounting and a virtual CPU timer facility layered on the hardware CPU timer, including multithreading scaling and stolen-time tracking.

## Important APIs and Data Structures
- `do_account_vtime()`: core accounting routine that reads lowcore timer fields, updates task counters, and advances virtual timers.
- `vtime_task_switch()`, `vtime_flush()`, `vtime_account_kernel()`, `vtime_account_softirq()`, `vtime_account_hardirq()`: entry points used from context-switch and interrupt paths.
- Virtual timer state is held in `virt_timer_list`, `virt_timer_current`, `virt_timer_elapsed`, and `struct vtimer_list`.
- Per-CPU multithreading scaling data: `mt_cycles[]`, `mt_scaling_mult`, `mt_scaling_div`, and `mt_scaling_jiffies`.

## Control Flow
- Accounting snapshots the hardware CPU timer and TOD clock, attributes elapsed ticks to user/guest/system/hardirq/softirq buckets via lowcore fields, and derives steal time from the remainder.
- Task switch and flush paths synchronize lowcore timer snapshots with the task’s saved thread accounting fields.
- Virtual timers are kept in an ordered list relative to a moving elapsed base; expiration drains ready timers to a callback list and requeues periodic timers.
- `vtime_init()` arms the maximum CPU timer slice and initializes MT scaling baselines when SMT is active.

## Dependencies
- s390 lowcore timer fields, CPU timer/TOD instructions, task accounting core, irq context helpers, and SMT capability data from `smp.c`.

## Integration Points
- Called from entry/context-switch code and `time.c` initialization.
- Exported virtual-timer operations support in-kernel consumers needing CPU-time-based timers rather than wall-clock timers.

## Risks
- The accounting model mixes hardware timer, TOD, and per-task saved state; bugs skew CPU usage, steal time, or scheduler statistics system-wide.
- Virtual timer ordering depends on relative elapsed-base arithmetic and correct synchronization around the timer list.

## Test/Build Signals
- Runtime signals include sane user/system/irq/steal accounting, functioning virtual timers, and no anomalies under SMT scaling.
- Consumers of exported timer APIs provide indirect validation when periodic and one-shot timers fire at expected virtual CPU usage intervals.
