# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/metricgroups.json

## Purpose
This JSON object defines human-readable descriptions for Grand Ridge metric groups. It documents grouping labels used by the Grand Ridge metric formulas rather than defining events or formulas itself.

## Important APIs/Data Structures
Unlike the event and metric files, this file is an object mapping group name to description string. Keys include `Flops`, `Ifetch`, `Load_Store_Miss`, `Mem_Exec`, `Power`, `Summary`, `TopdownL1`, `TopdownL2`, `TopdownL3`, `load_store_bound`, and detailed `tma_*_group` names.

## Control Flow
There is no procedural flow. Consumers use this object as a lookup table after metric records select a `MetricGroup`; the group name can be resolved to a description for display or categorization.

## Dependencies
The file depends on group names used in `grr-metrics.json`. It does not reference event encodings, counters, masks, sample periods, or metric expressions.

## Integration Points
This is the label layer for Grand Ridge metrics. The top-down group names align with semicolon-separated `MetricGroup` values in `grr-metrics.json`, and the general groups align with workload summaries such as power, flops, instruction fetch, memory execution, and load/store misses.

## Risks
Consumers expecting an array will fail; this file is a JSON object. Some names are display groups such as `TopdownL1`, while others are subgroup identifiers such as `tma_frontend_bound_group`; collapsing them can lose hierarchy. Descriptions are generic and should not be treated as formulas.

## Test/Build Signals
The file parsed as a JSON object with 21 keys. Its content is limited to group-description strings and contains no event or metric records.
