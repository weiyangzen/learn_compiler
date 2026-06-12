# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/cpuidle_sysfs.c

## Purpose
This file implements the generic sysfs-backed idle monitor named `Idle_Stats`. It measures cpuidle state residency by sampling kernel-provided `time` counters before and after a measurement interval.

## Important APIs/Data Structures
The exported monitor is `cpuidle_sysfs_monitor`. It uses a fixed `cpuidle_cstates` array with maximum 10 states and per-CPU two-dimensional `previous_count` and `current_count` arrays. Callback functions are `cpuidle_start`, `cpuidle_stop`, `cpuidle_get_count_percent`, `cpuidle_register`, and `cpuidle_unregister`.

## Control Flow
Registration picks the current CPU, uses its cpuidle state count as the monitor-wide state count, reads names/descriptions, maps some Intel idle names and POWER stop names into compact labels, fills cstate callback metadata, and allocates per-CPU counters. Start samples every state time for every CPU. Stop records elapsed wall time and current state times. The percent callback divides each state delta by the elapsed microseconds.

## Dependencies
It depends on libcpuidle, `sched_getcpu`, monitor framework types, `timespec_diff_us`, and helper debug/i18n macros.

## Integration Points
This monitor is always listed in `idle_monitors.def`, including non-x86 builds. It provides a non-root fallback monitor for `cpupower monitor` when hardware MSR/PCI monitors are unavailable.

## Risks
The maximum of 10 states can be exceeded by unusual platforms. The code assumes all CPUs have the same number of idle states as the current CPU. Allocations are not checked. The first debug print in the percent callback logs `*percent` before assignment.

## Test/Build Signals
Runtime tests should cover systems with no cpuidle states, Intel idle naming, POWER stop-state name mapping, offline CPUs, and varying state counts. `cpupower monitor -l` should list `Idle_Stats`, and interval output should show percentages without root.
