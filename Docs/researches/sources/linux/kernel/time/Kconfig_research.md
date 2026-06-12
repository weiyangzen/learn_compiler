# Research: sources/linux/kernel/time/Kconfig

## Purpose
This Kconfig file defines timer and timekeeping subsystem configuration symbols. It controls generic clockevent support, clocksource watchdogs, high-resolution timers, tickless modes, context tracking, POSIX CPU timer task-work mode, auxiliary POSIX clocks, and KUnit test selection for time code.

## Important APIs/data structures
- Architecture-selectable symbols include `CLOCKSOURCE_WATCHDOG`, `ARCH_CLOCKSOURCE_INIT`, `ARCH_WANTS_CLOCKSOURCE_READ_INLINE`, `GENERIC_TIME_VSYSCALL`, and broadcast-related clockevent options.
- `GENERIC_CLOCKEVENTS` defaults on unless `LEGACY_TIMER_TICK` is selected.
- `HRTIMER_REARM_DEFERRED` depends on generic entry/TIF bits, high-resolution timers, and scheduler hrtick support.
- `HAVE_POSIX_CPU_TIMERS_TASK_WORK` enables `POSIX_CPU_TIMERS_TASK_WORK`.
- The "Timer tick handling" choice selects `HZ_PERIODIC`, `NO_HZ_IDLE`, or `NO_HZ_FULL`.
- `CONTEXT_TRACKING`, `CONTEXT_TRACKING_IDLE`, `CONTEXT_TRACKING_USER`, and `CONTEXT_TRACKING_USER_FORCE` configure RCU/user/idle context tracking.
- `HIGH_RES_TIMERS` selects `TICK_ONESHOT`.

## Control flow
Kconfig dependency flow determines which source files and runtime modes are compiled. Selecting tickless idle or full dynticks enables `NO_HZ_COMMON` and oneshot tick support. `NO_HZ_FULL` additionally requires SMP, user context tracking, and generic virtual CPU accounting and selects RCU no-callback, CPU isolation, IRQ work, and virtual CPU accounting.

## Dependencies
The file depends on architecture-provided capabilities such as context tracking and clockevent support, core timer symbols like `POSIX_TIMERS`, scheduler hrtick support, KUnit, SMP, and RCU options.

## Integration points
`sources/linux/kernel/time/Makefile` consumes many of these symbols to decide which time subsystem objects to build. Other kernel subsystems rely on selected symbols for tick behavior, CPU isolation, RCU quiescent-state tracking, and hrtimer rearming semantics.

## Risks
Misconfigured dependencies can produce impossible timer modes, especially around `NO_HZ_FULL`, context tracking, and virtual CPU accounting. The legacy `NO_HZ` compatibility symbol exists to support old config files, so removing or changing it may break defconfig migration.

## Test/build signals
Configuration tests should cover periodic tick, idle dynticks, full dynticks, high-resolution timers, legacy timer tick, and KUnit time tests. Build results should be checked together with the time Makefile because symbol selection directly changes object inclusion.
