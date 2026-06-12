# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/nhm_idle.c

## Purpose
This x86-only monitor reports Intel Nehalem-style core and package C-state residency counters.

## Important APIs/Data Structures
The exported monitor is `intel_nhm_monitor`. It reports `C3`, `C6`, `PC3`, and `PC6` using MSRs for core/package C3/C6 residency plus TSC for normalization. State arrays store previous/current per-CPU counts and validity.

## Control Flow
Registration requires Intel vendor, invariant TSC, and APERF capability, then allocates per-state arrays and returns the monitor. Start reads TSC on `base_cpu`, samples every state MSR for every CPU, and records previous counts. Stop reads TSC and current counts. The percent callback divides counter deltas by the TSC delta.

## Dependencies
It depends on x86 MSR access, cpupower CPU capability flags, monitor framework types, and root access.

## Integration Points
Included in `idle_monitors.def` on x86. The monitor command attempts registration and includes it in interval output if hardware/capability checks pass.

## Risks
The registration check is broad for Intel systems with invariant TSC and APERF; unsupported MSRs may only fail during sampling, yielding invalid cells. Allocations are unchecked. Validity handling can mark a CPU valid if either start or stop succeeds. The TSC denominator is shared across CPUs and assumes synchronized invariant TSC.

## Test/Build Signals
Runtime tests should cover Nehalem/Westmere systems, newer Intel systems where MSRs may or may not match, non-root filtering, missing msr module, and percentage sanity during idle/load intervals.
