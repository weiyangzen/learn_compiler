# Research: sources/linux/kernel/time/clocksource-wdtest.c

## Purpose
`clocksource-wdtest.c` is a clocksource watchdog unit-test module. It registers a synthetic clocksource backed by `ktime_get_raw_fast_ns()` and injects timing faults so the watchdog machinery can validate normal operation, readout timeouts, frequency skew detection, and per-CPU skew detection.

## Important APIs/Data Structures
The test state is represented by `enum wdtest_states`: no injection, artificial delay, positive skew, negative skew, and a per-CPU modifier bit. Global variables `wdtest_state`, `wdtest_test_count`, `wdtest_last_ts`, and `wdtest_offset` coordinate progress and skew calculation. The synthetic `clocksource_wdtest_ktime` has `CLOCK_SOURCE_IS_CONTINUOUS`, `CLOCK_SOURCE_CALIBRATED`, `CLOCK_SOURCE_MUST_VERIFY`, and `CLOCK_SOURCE_WDTEST` flags, with optional `CLOCK_SOURCE_WDTEST_PERCPU`.

## Control Flow
Module initialization starts `wdtest_func()` in a kthread. The thread first registers the test clocksource, then runs `wdtest_run(false)` and `wdtest_run(true)`. Each scenario calls `wdtest_execute()`, which resets and re-registers the clocksource with the requested injection mode, then polls until either the expected clocksource flag appears or a call-count timeout is reached.

`wdtest_ktime_read()` updates the test interval every watchdog-scale period and injects behavior based on state. Delay injection calls `udelay(500)`, positive and negative modes offset returned cycles, and per-CPU mode affects only the remote watchdog readout path through `cs->wd_cpu`.

## Dependencies
The file depends on the core clocksource registration/unregistration APIs, the clocksource watchdog implementation, kthreads, delays, and timekeeping internals. It includes `tick-internal.h` and `timekeeping_internal.h` to match the internal clocksource watchdog test surface.

## Integration Points
It integrates directly with `clocksource_register_khz()` and `clocksource_unregister()`. Its flags are recognized by `clocksource.c`, which skips normal selection for watchdog test clocks and has special handling for `CLOCK_SOURCE_WDTEST_PERCPU`. The test depends on watchdog scans changing `CLOCK_SOURCE_VALID_FOR_HRES` or `CLOCK_SOURCE_UNSTABLE` flags.

## Risks
The test is timing-sensitive. Slow systems, unusual watchdog intervals, or stalled kthreads may cause timeouts that look like failures. Per-CPU behavior requires online CPUs and watchdog remote-check support to exercise the intended path. Since it unregisters and re-registers the same static clocksource repeatedly, cleanup and list state must remain balanced.

## Test/Build Signals
The expected success signal is `Success: All tests passed` from the kthread. Failure paths log unexpected unstable/highres flags or timeout messages. The file is controlled by the test module configuration and exports module metadata; when built in rather than as a module, the thread exits after running tests instead of sleeping until module removal.
