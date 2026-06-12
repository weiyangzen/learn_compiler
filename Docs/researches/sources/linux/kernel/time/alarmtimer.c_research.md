# Research: sources/linux/kernel/time/alarmtimer.c

## Purpose
`alarmtimer.c` implements alarm timers: hrtimer-like timers that can also program an RTC wake alarm during suspend. It backs the `CLOCK_REALTIME_ALARM` and `CLOCK_BOOTTIME_ALARM` POSIX clock interfaces when POSIX timers are enabled, and provides exported in-kernel helpers for initializing, starting, canceling, forwarding, and querying alarms.

## Important APIs/Data Structures
The central data structure is the static `alarm_bases[ALARM_NUMTYPE]` array. Each `struct alarm_base` owns a spinlock, timerqueue, root time accessor, namespace-aware timespec accessor, and base clock ID. Public kernel APIs include `alarm_init()`, `alarm_start()`, `alarm_start_relative()`, `alarm_restart()`, `alarm_try_to_cancel()`, `alarm_cancel()`, `alarm_forward()`, `alarm_forward_now()`, and `alarm_expires_remaining()`. With `CONFIG_RTC_CLASS`, `alarmtimer_get_rtcdev()` exposes the selected RTC device and the file maintains global RTC state in `rtctimer`, `rtcdev`, and `rtcdev_lock`. With `CONFIG_POSIX_TIMERS`, it defines `const struct k_clock alarm_clock`.

## Control Flow
Initialization in `alarmtimer_init()` sets up realtime and boottime alarm bases, initializes queues and locks, registers an RTC class interface, and registers the platform driver used for PM callbacks. `alarm_start()` stores an absolute expiry in the timerqueue and starts the embedded hrtimer. `alarmtimer_fired()` dequeues the alarm under the base lock, invokes the alarm callback, traces the fire event, and does not restart the hrtimer directly. Periodic behavior is handled by callers through `alarm_forward()` and `alarm_restart()` or through the POSIX timer callbacks.

Suspend flow scans all alarm bases plus freezer-created nanosleep wakeups, chooses the nearest expiry, bounds it through the RTC device, and starts an `rtc_timer`. Resume cancels the RTC timer. POSIX `clock_nanosleep()` against alarm clocks creates an on-stack alarm, converts relative or namespace-adjusted absolute times, sleeps interruptibly, handles freezer state, and installs restart-block state for relative sleeps.

## Dependencies
This file depends on hrtimers, timerqueues, RTC class/device APIs, platform device/driver registration, freezer state, POSIX timer core callbacks from `posix-timers.h`, tracepoints, and time namespaces via `timens_ktime_to_host()` and `timens_add_boottime()`. Several paths are compiled out when `CONFIG_RTC_CLASS` or `CONFIG_POSIX_TIMERS` is disabled.

## Integration Points
It integrates with the RTC subsystem to discover wake-capable alarm RTCs, with PM suspend/resume through `alarmtimer_pm_ops`, with POSIX timers through `alarm_clock`, with `clock_nanosleep()` restart blocks, and with hrtimer infrastructure for actual in-kernel expiry handling. It also exports functions for other kernel subsystems to use alarm timers directly.

## Risks
RTC selection is global and guarded by `rtcdev_lock`; incorrect lifetime handling would affect all alarm-clock users. The suspend path must reject near-term alarms to avoid suspending through an imminent wakeup. Timerqueue state and hrtimer state must stay synchronized under `alarm_base.lock`; mismatches can lose alarms or leave stale queue nodes. Namespace conversion matters for absolute sleeps on namespaced clocks. Capability checks for `CAP_WAKE_ALARM` are part of the user-visible security contract.

## Test/Build Signals
Build coverage depends on `CONFIG_RTC_CLASS`, `CONFIG_POSIX_TIMERS`, `CONFIG_COMPAT`, and time namespace support. Useful runtime signals include trace events from `trace/events/alarmtimer.h`, suspend/resume wake behavior with RTC hardware, POSIX alarm-clock timer creation failures when no RTC exists, and nanosleep restart/copyout behavior under signals and freezer transitions.
