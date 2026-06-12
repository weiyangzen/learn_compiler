# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/metricgroups.json

## Purpose

`metricgroups.json` defines display descriptions for Haswell metric groups. It gives human-readable meanings to group keys used by Haswell metrics, especially Top-Down Microarchitecture Analysis groups and issue-oriented `tma_*` categories.

## Important APIs/Data Structures

Unlike the event files, this file is a JSON object rather than an array. Each property name is a metric group key, and each string value is the group's description. Keys include broad groups such as `Backend`, `Frontend`, `Power`, `Summary`, `Mem`, and `Pipeline`, top-down levels such as `TopdownL1` through `TopdownL6`, aliases such as `tma_L1_group`, and detailed groups such as `tma_backend_bound_group`, `tma_fetch_latency_group`, `tma_l1_bound_group`, and `tma_ports_utilization_group`.

## Control Flow

There is no executable control flow in the file. Perf loads the object as metadata, then uses group keys referenced by metric descriptors to attach descriptions to metric listings and grouped metric displays. When a metric has a semicolon-separated `MetricGroup` value, each group token can be resolved through this map.

## Dependencies

The map depends on group names being spelled exactly as they appear in `hsw-metrics.json`. It also depends on perf's pmu-events generator understanding the object-shaped metric group schema. The top-down descriptions depend on the hierarchy implied by Haswell's metric names and `MetricGroup` assignments.

## Integration Points

This file is the naming bridge between raw metric definitions and user-facing grouping in perf. It helps `perf list` and metric discovery show coherent descriptions for high-level groups, top-down levels, and issue-specific groupings such as memory bandwidth, branch mispredicts, machine clears, and TLB-related bottlenecks.

## Risks

The main risk is orphaning or mislabeling groups. A typo in either this file or a metric's `MetricGroup` string leaves users with missing descriptions or confusing grouping. Because many descriptions are intentionally generic, duplicated or near-duplicated group names such as `MachineClears` and `Machine_Clears` must remain deliberate rather than accidental.

## Test/Build Signals

Signals include successful JSON parsing as an object, successful pmu-events generation, and `perf list` displaying descriptions for Haswell metric groups. A useful consistency check is comparing all `MetricGroup` tokens in `hsw-metrics.json` with keys in this file to detect missing or unused group descriptions.
