# Research: sources/linux/kernel/time/clocksource.c

## Purpose
`clocksource.c` manages clocksource drivers: registration, rating-based selection, watchdog verification, suspend-time measurement, frequency conversion setup, sysfs controls, and boot-time override handling. Clocksources provide monotonically increasing cycle counters used by timekeeping.

## Important APIs/Data Structures
Global state includes `curr_clocksource`, `suspend_clocksource`, `clocksource_list`, `clocksource_mutex`, `override_name`, and `suspend_start`. Public APIs include `clocks_calc_mult_shift()`, `clocksource_mark_unstable()`, `clocksource_start_suspend_timing()`, `clocksource_stop_suspend_timing()`, `clocksource_suspend()`, `clocksource_resume()`, `clocksource_touch_watchdog()`, `clocks_calc_max_nsecs()`, `__clocksource_update_freq_scale()`, `__clocksource_register_scale()`, and `clocksource_unregister()`.

When `CONFIG_CLOCKSOURCE_WATCHDOG` is enabled, additional state includes `watchdog_list`, selected `watchdog`, watchdog timer/work, `watchdog_lock`, reset flags, per-CPU `watchdog_cpu_data`, and shared `watchdog_data`.

## Control Flow
Registration initializes architecture state, validates IDs and VDSO mode, computes mult/shift/max deferment values, inserts the clocksource by rating, enrolls it in watchdog handling, runs clocksource selection, selects a watchdog, and evaluates it as a suspend clocksource. Boot completion sets the initial current clocksource, marks boot finished, runs watchdog cleanup, and selects the best clocksource.

Selection prefers the highest-rated registered source, filters for high-resolution validity when oneshot mode is active, skips watchdog test clocks, and honors `clocksource=` overrides when valid. `timekeeping_notify()` performs the actual switch.

The watchdog periodically compares each watched source against the watchdog clocksource, validates readout latency, checks frequency skew, optionally checks remote CPU skew, and either marks the source high-resolution-capable, retries, or demotes it as unstable. A kthread performs re-rating and reselection after unstable detection or highres reselect requests.

## Dependencies
The file depends on core clocksource APIs, CPU/SMP helpers, timers, kthreads, device/sysfs APIs, topology/NUMA distance, tick/oneshot state, and `timekeeping_internal.h`. It shares `clocks_calc_mult_shift()` with clockevent math.

## Integration Points
Timekeeping consumes selected clocksources through `timekeeping_notify()`. Tick/high-resolution mode observes `CLOCK_SOURCE_VALID_FOR_HRES`. Sysfs exposes `current_clocksource`, `available_clocksource`, and `unbind_clocksource`. Suspend/resume timekeeping calls the suspend timing functions. Boot parameters `clocksource=` and deprecated `clock=` feed `override_name`.

## Risks
Clocksource watchdog locking spans timer, workqueue, kthread, and sysfs paths; wrong ordering can deadlock or miss demotion. Mult/shift/max-cycle math must avoid overflow across counter widths and NTP adjustment ranges. Incorrect watchdog skew thresholds can falsely mark stable hardware unstable or accept broken counters. Unbinding the current, watchdog, or suspend clocksource requires safe fallback selection.

## Test/Build Signals
Important build guards are `CONFIG_CLOCKSOURCE_WATCHDOG` and `CONFIG_SYSFS`. Runtime signals include `Switched to clocksource ...`, watchdog frequency/skew warnings, sysfs list contents, successful boot override selection, and stable suspend-time accounting. `clocksource-wdtest.c` provides targeted watchdog test coverage.
