# Research: sources/linux/drivers/thermal/cpufreq_cooling.c

## Purpose
This file implements thermal cooling devices backed by CPU frequency limits. It lets thermal governors throttle CPUs by lowering the cpufreq policy maximum and, when an Energy Model is available, participate in power allocation.

## Important APIs/Data Structures
`struct cpufreq_cooling_device` stores the cpufreq policy, current cooling state, max level, `freq_qos_request`, optional Energy Model domain, and idle-time accounting. Exported APIs are `cpufreq_cooling_register()`, `of_cpufreq_cooling_register()`, and `cpufreq_cooling_unregister()`.

## Control Flow
Registration validates the cpufreq policy, counts valid frequency-table entries, allocates idle accounting, optionally enables power callbacks if the EM matches the policy span, creates a `FREQ_QOS_MAX` request, and registers a thermal cooling device. State changes translate the cooling state to a target frequency and update the QoS request. Power callbacks estimate requested power from load and EM data, and translate between states and milliwatts.

## Dependencies
The file depends on cpufreq policies/tables, CPU masks, thermal cooling devices, `freq_qos`, optional `CONFIG_THERMAL_GOV_POWER_ALLOCATOR`, Energy Model, OPP/PM QoS headers, and thermal tracepoints.

## Integration Points
CPU drivers call the exported registration APIs, and device-tree `#cooling-cells` connects CPUs to thermal zones. Power allocator governors use `get_requested_power`, `state2power`, and `power2state` when available.

## Risks
Frequency-table ordering and EM performance-state ordering must stay aligned. Mismatched EM CPU spans are rejected, but missing EM degrades power-aware behavior. QoS update failures can leave stale thermal limits.

## Test/Build Signals
Build with cpufreq, thermal cooling, and optional power allocator/EM configs. Runtime signals include a `cpufreq-*` cooling device, changing max frequency under thermal state transitions, and tracepoints for CPU power limiting when power allocator is active.
