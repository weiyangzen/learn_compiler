# Research: sources/linux/kernel/time/tick-common.c

## Purpose
This file contains the base generic clockevents tick management code. It owns per-CPU tick device selection, periodic tick handling, timekeeping CPU assignment, device replacement, broadcast integration, CPU hotplug shutdown, suspend/resume, freeze/unfreeze coordination, and tick subsystem initialization.

## Important APIs/data structures
Important globals are per-CPU `tick_cpu_device`, `tick_next_period`, and `tick_do_timer_cpu`; under NO_HZ_FULL it also tracks `tick_do_timer_boot_cpu`. Public/internal APIs include `tick_get_device()`, `tick_is_oneshot_available()`, `tick_handle_periodic()`, `tick_setup_periodic()`, `tick_install_replacement()`, `tick_check_replacement()`, `tick_check_new_device()`, `tick_broadcast_oneshot_control()`, `tick_assert_timekeeping_handover()`, `tick_cpu_dying()`, `tick_shutdown()`, `tick_suspend_local()`, `tick_resume_local()`, `tick_suspend()`, `tick_resume()`, `tick_freeze()`, `tick_unfreeze()`, and `tick_init()`.

## Control flow
Periodic tick interrupts call `tick_handle_periodic()`, which runs `tick_periodic()`, advances jiffies and wall time on the current `tick_do_timer_cpu`, performs process accounting, and programs the next event for oneshot-only devices. Device setup assigns initial timekeeping duty, initializes periodic mode, preserves an existing handler/next event across replacement, pins non-per-CPU devices by IRQ affinity, and either hands the device to broadcast support or configures periodic/oneshot mode. New clockevents are accepted if they are per-CPU suitable and preferred by oneshot capability/rating. Suspend and resume shut down and restore local and broadcast tick devices; freeze/unfreeze coordinate final CPU timekeeping suspend with `sched_clock` and timekeeping.

## Dependencies
The file depends on clockevents, timekeeping/jiffies locks, scheduler process accounting, profiling, CPU hotplug, broadcast tick support, hrtimer resume, suspend tracing, syscore timekeeping hooks, lockdep wait maps, and NO_HZ helpers from `tick-sched.c`.

## Integration points
`tick-broadcast.c` is used to install broadcast devices and manage C3STOP mode. `tick-oneshot.c` is used for oneshot availability and setup. `tick-sched.c` initializes NO_HZ and handles tick scheduler state. `sched_clock.c` suspend/resume is coordinated in freeze/unfreeze. Clockevent registration paths call `tick_check_new_device()` to decide whether a device becomes the local tick device or broadcast device.

## Risks
Timekeeping duty handoff via `tick_do_timer_cpu` is critical; a bad handoff can stall jiffies or make multiple CPUs contend unnecessarily. Device replacement must avoid returning the broadcast device to clockevents incorrectly. Periodic emulation on oneshot hardware must avoid infinite loops if timekeeping is not valid for high resolution. Freeze/unfreeze assumes constrained concurrency and must preserve lockdep correctness on PREEMPT_RT.

## Test/build signals
Signals include clockevent registration logs, stable jiffies/wall time under periodic and oneshot devices, CPU hotplug with timekeeper migration, suspend/resume and freeze/unfreeze cycles, broadcast device transitions, and NO_HZ/full-dynticks boot configurations.
