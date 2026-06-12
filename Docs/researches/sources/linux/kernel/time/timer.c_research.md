# Research: sources/linux/kernel/time/timer.c

## Purpose
`timer.c` implements the kernel's low-resolution timer wheel, jiffies update support, timer add/modify/delete/shutdown APIs, softirq expiry, NO_HZ timer-base idle handling, timer migration, CPU hotplug migration, and process tick integration.

## Important APIs/Data Structures
- `jiffies_64`: exported global jiffies counter.
- `struct timer_base`: per-CPU timer wheel state, including lock, current running timer, base clock, next expiry, pending bitmap, and bucket vectors.
- Timer wheel constants: `LVL_DEPTH`, `LVL_SIZE`, `WHEEL_SIZE`, `WHEEL_TIMEOUT_CUTOFF`, and level granularity macros.
- Public timer APIs: `timer_init_key()`, `add_timer()`, `add_timer_local()`, `add_timer_global()`, `add_timer_on()`, `mod_timer()`, `mod_timer_pending()`, `timer_reduce()`, `timer_delete()`, `timer_shutdown()`, `timer_delete_sync_try()`, `timer_delete_sync()`, and `timer_shutdown_sync()`.
- Tick/process APIs: `update_process_times()`, `do_timer()`, `get_next_timer_interrupt()`, `timer_base_try_to_set_idle()`, `timer_clear_idle()`, `timers_prepare_cpu()`, `timers_dead_cpu()`, and `timers_init()`.

## Control Flow
Timer initialization records the callback, flags, CPU base bits, and lockdep state. Add/modify operations enter `__mod_timer()`, lock the timer's current base, reject shutdown timers, optionally optimize same-bucket updates, detach existing entries, migrate to the current or requested CPU base when safe, set the new expiry, calculate a wheel bucket, enqueue the timer, update `next_expiry`, and wake an idle NO_HZ CPU if needed.

Expiry runs from `TIMER_SOFTIRQ`. `run_local_timers()` is called from the tick path, runs hrtimer queues, and raises the timer softirq when any base has reached `next_expiry`. `__run_timers()` collects expired buckets by level, advances the base clock, recalculates the next expiry, and calls each timer callback outside the base lock. `base->running_timer` lets deletion/synchronization detect callbacks in progress.

Deletion paths split into non-sync, try-sync, sync, and shutdown variants. Shutdown sets `timer->function = NULL` under the base lock so future rearms are silently ignored. Sync deletion loops while the callback is running; PREEMPT_RT adds an expiry lock and waiter path to avoid priority inversion when timer callbacks run in threaded softirq context.

NO_HZ support maintains local, global, and deferrable bases when configured. Next-event calculation compares local/global timer bases, hrtimer events, and optional timer migration hierarchy state to decide whether a CPU can stop its tick. CPU hotplug migrates all wheel buckets from a dead CPU to the current CPU.

## Dependencies
The file depends on jiffies, interrupt/softirq, per-CPU data, CPU hotplug, tick/nohz internals, hrtimers, POSIX CPU timers, RCU scheduler tick hooks, debug objects, lockdep, tracepoints, sysctl, and optional timer migration support.

## Integration Points
- Kernel subsystems use the exported timer APIs for jiffies-based timeouts.
- The scheduler tick calls `update_process_times()`, which accounts process time, runs local timers, calls RCU and scheduler tick hooks, and runs POSIX CPU timers.
- NO_HZ/tick code calls `get_next_timer_interrupt()`, `timer_base_try_to_set_idle()`, and `timer_clear_idle()`.
- CPU hotplug code calls `timers_prepare_cpu()` and `timers_dead_cpu()`.
- `/proc/sys/kernel/timer_migration` controls migration when SMP, sysctl, and NO_HZ support are enabled.

## Risks
- Timer synchronization rules are strict. Calling `timer_delete_sync()` while holding locks needed by the callback can deadlock, especially for non-IRQ-safe timers.
- `timer->function == NULL` is the shutdown sentinel; callback setup and teardown code must reinitialize timers before reuse.
- Wheel granularity intentionally delays long timeouts. Code needing precise expiry should use hrtimers.
- Remote enqueue and NO_HZ idle state use lockless reads/writes in documented cases; worst-case behavior is usually a superfluous IPI or one-jiffy delay, but changes here can affect power and latency.
- CPU hotplug migration must preserve base locking order and timer flags, or timers can be lost or executed on the wrong CPU.

## Test/Build Signals
- Build combinations should include `CONFIG_NO_HZ_COMMON`, `CONFIG_SMP`, `CONFIG_PREEMPT_RT`, `CONFIG_HOTPLUG_CPU`, `CONFIG_DEBUG_OBJECTS_TIMERS`, `CONFIG_SYSCTL`, and `CONFIG_POSIX_TIMERS`.
- Runtime tests should cover add/modify/delete, same-bucket optimization, shutdown no-rearm behavior, sync deletion against running callbacks, pinned and deferrable timers, NO_HZ idle wakeups, timer migration sysctl behavior, CPU hotplug migration, and trace/debug-object warnings for misuse.
- Lockdep and timer tracepoints are key signals for synchronization regressions.
