# Research: sources/linux/tools/power/cpupower/lib/cpufreq.c

## Purpose

`cpufreq.c` implements libcpupower's cpufreq sysfs read/write API for current frequencies, limits, drivers, governors, policies, related CPUs, available frequencies, stats, and policy changes.

## Important APIs and Data Structures

It implements the public functions declared in `cpufreq.h`, including `cpufreq_get_freq_kernel()`, `cpufreq_get_hardware_limits()`, `cpufreq_get_policy()`, list getters/free functions, `cpufreq_set_policy()`, `cpufreq_modify_policy_*()`, `cpufreq_set_frequency()`, `cpufreq_get_stats()`, and `cpufreq_get_sysfs_value_from_table()`. Internal enums map numeric, string, and writable sysfs files.

## Control Flow

Helpers build `/sys/devices/system/cpu/cpuN/cpufreq/...` paths, read strings or numbers, parse whitespace-separated lists into linked lists, and write policy values. Policy setting verifies governor names, orders min/max writes to avoid invalid transient limits, and finally writes the governor. Fixed-frequency setting switches to the userspace governor before writing `scaling_setspeed`.

## Dependencies

It depends on POSIX file APIs, libcpupower internal sysfs helpers, and kernel cpufreq sysfs files including optional stats and boost entries.

## Integration Points

This is the core library used by the `cpupower` CLI, cpufreq-bench, and Python bindings.

## Risks

Many failures collapse to zero or `NULL`, which can hide missing sysfs versus real values. Linked-list allocation paths must free partially built lists correctly. Governor validation limits names to 19 characters and a restricted character set.

## Test and Build Signals

Signals include library builds, `cpupower frequency-info` matching sysfs, successful min/max/governor changes as root, correct freeing under valgrind, and graceful behavior when optional stats files are absent.
