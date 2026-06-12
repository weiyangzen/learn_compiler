# Research: sources/linux/tools/power/cpupower/lib/cpupower_intern.h

## Purpose

`cpupower_intern.h` defines private constants and helper prototypes shared by libcpupower implementation files.

## Important APIs and Data Structures

It defines `PATH_TO_CPU` as `/sys/devices/system/cpu/`, default `MAX_LINE_LEN`, `SYSFS_PATH_MAX`, and prototypes for `is_valid_path()`, `cpupower_read_sysfs()`, and `cpupower_write_sysfs()`.

## Control Flow

The header has no executable flow. It standardizes path and buffer sizes used by cpufreq, cpuidle, CPPC, and topology helpers.

## Dependencies

It depends on implementation in `cpupower.c` and the Linux sysfs CPU hierarchy.

## Integration Points

This is an internal library contract, not a public installed API, used to keep sysfs access behavior consistent across libcpupower modules.

## Risks

The fixed `SYSFS_PATH_MAX` can truncate unexpectedly long paths. Changes to `PATH_TO_CPU` affect every library subsystem.

## Test and Build Signals

Signals include all libcpupower objects compiling and sysfs helpers producing correct paths for cpufreq, cpuidle, CPPC, and topology files.
