# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/mperf_monitor.c

## Purpose
This x86-only monitor uses APERF/MPERF counters to report C0 time, aggregate idle Cx time, and average frequency including boost.

## Important APIs/Data Structures
The exported monitor is `mperf_monitor`. It reports `C0`, `Cx`, and `Freq` states. It stores per-CPU APERF/MPERF previous/current counts, TSC start/end counts, wall-clock start/end times, validity flags, and a maximum-frequency mode (`MAX_FREQ_TSC_REF` or `MAX_FREQ_SYSFS`).

## Control Flow
Registration requires `CPUPOWER_CAP_APERF`, initializes the max-frequency reference from invariant TSC or cpufreq hardware limits, enables per-CPU scheduling on AMD, allocates arrays, and returns the monitor. Start records time, TSC, and APERF/MPERF for every CPU. Stop repeats sampling. Percentage callbacks compute C0 from MPERF divided by TSC or max-frequency*time and derive Cx as 100-C0. Frequency callback computes `max_frequency * aperf_diff / mperf_diff`.

## Dependencies
It depends on x86 MSR access, optional AMD RDPRU instruction support, cpufreq hardware limits, CPU capability bits, monitor framework timing, and root access.

## Integration Points
`cpupower monitor` registers it through `idle_monitors.def`. `cpufreq-info` uses related APERF capability for hardware-frequency reporting, but this file specifically provides interval monitor output.

## Risks
APERF/MPERF deltas can be zero, leading to division by zero in the frequency callback. Allocations are unchecked. `is_valid[cpu] |= !ret` can hide one failed sample if the other succeeds. Binding the process to CPUs changes affinity during sampling. TSC reference assumptions vary by CPU/vendor and virtualization environment.

## Test/Build Signals
Runtime tests need x86 APERF/MPERF support and root/MSR or AMD RDPRU access. Validate registration, C0/Cx sums, average frequency under load/idle/boost, fallback to sysfs max frequency, and graceful failure on systems without MSR access.
