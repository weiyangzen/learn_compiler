# Research: sources/linux/kernel/power/suspend_test.c

## Purpose
`suspend_test.c` provides a boot-time suspend self-test facility driven by the `test_suspend` kernel parameter. It programs an RTC wakealarm, enters a selected suspend state, and measures suspend/resume component durations.

## Important APIs/Data Structures
- `suspend_test_start()` records the current `jiffies` before a measured suspend/resume segment.
- `suspend_test_finish(const char *label)` logs elapsed time and warns if a component exceeds `TEST_SUSPEND_SECONDS`.
- `test_wakealarm()` programs an RTC alarm and attempts `mem`, `standby`, or `freeze` suspend with fallbacks.
- `setup_test_suspend()` parses `test_suspend=<state>[,<repeat>]`.
- `test_suspend()` finds a wakealarm-capable RTC and runs the requested test at late init.
- `test_repeat_count_max` and `test_repeat_count_current` control repeated cycles.

## Control Flow
At boot, `setup_test_suspend()` records the requested suspend label and optional repeat count. The `late_initcall` handler verifies that the requested state is currently exposed in `pm_states[]`, finds an RTC device whose parent can wake the system, opens it, and calls `test_wakealarm()`.

Each test iteration reads the RTC time, sets an alarm ten seconds in the future, and calls `pm_suspend()` for the requested state. If `mem` returns `-ENODEV`, it falls back to standby; if standby fails, it falls back to suspend-to-idle. After all repetitions, it disables the alarm to handle platforms that do not automatically clear it.

## Dependencies
- RTC class APIs, wakealarm feature bits, and `device_may_wakeup()`.
- Suspend labels and `pm_suspend()` from the suspend core.
- `jiffies` timing and kernel init parameter parsing.
- `power.h` for shared suspend state labels and prototypes.

## Integration Points
- `suspend.c` calls `suspend_test_start()` and `suspend_test_finish()` around device suspend and resume timing when `CONFIG_PM_TEST_SUSPEND` is enabled.
- The boot parameter `test_suspend` triggers autonomous suspend testing after PM and RTC initialization.
- Logs and warnings integrate with normal kernel diagnostics rather than a structured test framework.

## Risks
- The timing source is `jiffies`, which may not reflect time spent in IRQ-disabled or deep suspend stages accurately.
- A ten-second RTC alarm may be too short for very slow suspend paths; warnings indicate the test interval may need adjustment.
- Test execution at boot can surprise systems if enabled accidentally.
- Platforms with missing or unreliable RTC wakealarm support cannot run the self-test.

## Test/Build Signals
- Build requires `CONFIG_PM_TEST_SUSPEND` and RTC support for meaningful runtime behavior.
- Runtime success logs `PM: test RTC wakeup from '<state>' suspend` and returns to boot after the alarm.
- Failure signals include `PM: no wakealarm-capable RTC driver is ready`, bad-state warnings, alarm programming errors, or `PM: suspend test failed`.
- Repetition is tested with `test_suspend=<state>,N`.
