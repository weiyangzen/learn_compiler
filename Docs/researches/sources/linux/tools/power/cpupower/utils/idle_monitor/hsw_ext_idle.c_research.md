# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/hsw_ext_idle.c

## Purpose
This x86-only monitor adds Haswell-specific package C8, C9, and C10 residency counters to cpupower monitor output.

## Important APIs/Data Structures
The exported monitor is `intel_hsw_ext_monitor`. It reports cstates `PC8`, `PC9`, and `PC10`, backed by MSRs `0x630`, `0x631`, and `0x632`. It stores global TSC start/end values, per-state per-CPU previous/current counters, and an `is_valid` array.

## Control Flow
Registration checks Intel vendor, family 6, and model 0x45, allocates arrays, and returns the monitor. Start reads each residency MSR for every CPU and then records TSC on `base_cpu`. Stop records TSC, reads current counters, and marks CPUs valid on successful reads. The percent callback divides counter deltas by the TSC delta.

## Dependencies
It depends on x86, MSR access, cpupower CPU model data, monitor framework callbacks, and root access.

## Integration Points
`idle_monitors.def` includes this monitor on x86. It is complementary to the Sandy Bridge monitor, which also registers on several Haswell models but lacks PC8-PC10 states.

## Risks
The model filter is narrow and only enables model 0x45. Allocations are not checked. A failed TSC read is not validated separately. `is_valid[cpu] |= success` means a CPU can remain valid if either start or stop read succeeds, even when one side failed.

## Test/Build Signals
Runtime tests need supported Haswell hardware and root/MSR access. Verify registration only on model 0x45, correct absence elsewhere, and reasonable PC8-PC10 percentages during idle intervals.
