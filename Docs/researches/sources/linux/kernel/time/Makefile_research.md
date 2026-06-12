# Research: sources/linux/kernel/time/Makefile

## Purpose
This Makefile selects the kernel time subsystem object files built for a given configuration. It wires core timekeeping, timers, hrtimers, POSIX timers, clockevents, tick handling, namespaces, debug, and test objects into `kernel/time/`.

## Important APIs/data structures
- Core objects always include `time.o`, `timer.o`, `hrtimer.o`, `sleep_timeout.o`, `timekeeping.o`, `ntp.o`, `clocksource.o`, `jiffies.o`, `timer_list.o`, `timeconv.o`, `timecounter.o`, and `alarmtimer.o`.
- `CONFIG_POSIX_TIMERS` selects POSIX timer objects; otherwise `posix-stubs.o` is built.
- `CONFIG_GENERIC_CLOCKEVENTS`, `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST`, and `CONFIG_TICK_ONESHOT` select clockevent and tick broadcast objects.
- Optional objects include `sched_clock.o`, `tick-legacy.o`, `timer_migration.o`, `vsyscall.o`, `timekeeping_debug.o`, `test_udelay.o`, time namespace objects, clocksource watchdog tests, and `time_test.o`.
- `CONFIG_TRACE_BRANCH_PROFILING` adds `-DDISABLE_BRANCH_PROFILING` to `sched_clock.o`.

## Control flow
Kbuild appends object files to `obj-y` or `obj-$(CONFIG_...)` based on configuration symbols. Conditional `ifeq` blocks choose POSIX timer implementations and broadcast hrtimer support, and restrict timer migration to SMP builds with `NO_HZ_COMMON`.

## Dependencies
The Makefile depends on symbols defined in `kernel/time/Kconfig` and elsewhere, including POSIX timers, generic clockevents, SMP, generic sched clock, generic gettimeofday, debugfs, time namespaces, and test options.

## Integration points
This file is the build integration point for the time subsystem. Its object choices must match Kconfig promises and the rest of the kernel's references to timekeeping, hrtimer, tick, and namespace functions.

## Risks
Wrong object selection can leave unresolved symbols or compile unused code paths. POSIX timer stubs must cover disabled timer APIs. `sched_clock.o` receives a special branch-profiling flag because branch profiling is not safe for `noinstr` paths.

## Test/build signals
Build matrices should include `CONFIG_POSIX_TIMERS=y/n`, generic clockevents with and without broadcast, `CONFIG_TICK_ONESHOT`, `CONFIG_LEGACY_TIMER_TICK`, `CONFIG_NO_HZ_COMMON` on SMP, time namespaces, debugfs, and `CONFIG_TIME_KUNIT_TEST`. Successful linkage across these combinations is the primary signal.
