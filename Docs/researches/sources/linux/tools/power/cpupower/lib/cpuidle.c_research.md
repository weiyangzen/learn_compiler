# Research: sources/linux/tools/power/cpupower/lib/cpuidle.c

## Purpose

`cpuidle.c` implements libcpupower accessors for per-CPU idle states and global cpuidle driver/governor sysfs data.

## Important APIs and Data Structures

It implements `cpuidle_is_state_disabled()`, `cpuidle_state_disable()`, latency/residency/usage/time getters, name/description getters, `cpuidle_state_count()`, `cpuidle_get_governor()`, and `cpuidle_get_driver()`. Internal enums map state value files, state string files, and global cpuidle string files.

## Control Flow

Per-state helpers construct `/sys/devices/system/cpu/cpuN/cpuidle/stateM/<file>` paths, test existence, read/parse values, duplicate strings, or write the `disable` file. State count walks state directories until one is missing. Global helpers read `/sys/devices/system/cpu/cpuidle/current_*` files, preferring read-only governor when available.

## Dependencies

It depends on POSIX `stat()`, `open()`, `read()`, `write()`, libcpupower sysfs helpers, and kernel cpuidle sysfs layout.

## Integration Points

The cpupower idle commands and Python bindings call these APIs to display and control C-state information.

## Risks

Disable support is kernel-dependent and returns negative sentinel values. String-returning APIs allocate memory but no matching `put` helper is declared here, so callers must free appropriately. State count returns unsigned values despite comments mentioning negative errors.

## Test and Build Signals

Signals include idle-info output matching sysfs, disable/enable returning documented values, correct state counts, and graceful zero/NULL returns on systems without cpuidle.
