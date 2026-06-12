# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/snb_idle.c

## Purpose
This x86-only monitor reports Sandy Bridge, Ivy Bridge, and selected Haswell core/package C-state residency counters.

## Important APIs/Data Structures
The exported monitor is `intel_snb_monitor`. It reports `C7`, `PC2`, and `PC7`, using MSRs `MSR_CORE_C7_RESIDENCY`, `MSR_PKG_C2_RESIDENCY`, `MSR_PKG_C7_RESIDENCY`, and TSC for normalization. Per-state arrays track previous/current counts and per-CPU validity.

## Control Flow
Registration checks Intel family 6 and an allowlist of SNB/IVB/HSW model IDs, allocates counter arrays, and returns the monitor. Start samples all state counters and then TSC. Stop records TSC, samples current counters, and the percent callback divides deltas by elapsed TSC ticks.

## Dependencies
It depends on x86 MSR access, cpupower CPU model data, monitor framework types, and root access.

## Integration Points
It is included by `idle_monitors.def` on x86 and participates in the generic `cpupower monitor` registration and output path. It may register alongside `intel_hsw_ext_monitor` on Haswell model 0x45.

## Risks
Model allowlisting requires maintenance for newer CPUs. Allocations are unchecked. As with other MSR monitors, validity handling can hide a failed sample on one side, and TSC synchronization is assumed. Unsupported MSRs on a nominally matching model produce `******` cells rather than clean registration failure.

## Test/Build Signals
Runtime tests should cover SNB, IVB, Haswell, nonmatching Intel, and non-root execution. Verify C7/PC2/PC7 percentages under idle and load and correct absence when MSR access is unavailable.
