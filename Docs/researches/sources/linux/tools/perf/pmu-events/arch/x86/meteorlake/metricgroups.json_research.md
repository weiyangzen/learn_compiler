# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/metricgroups.json

## Purpose
Defines human-readable descriptions for Meteor Lake perf metric groups. The file maps 148 group-name strings to short descriptions, covering topdown levels, legacy spreadsheet-derived categories, issue tags, and many `tma_*_group` categories used to organize perf metrics.

## Important APIs/data structures
Unlike event files, this file is a JSON object rather than an array. Each key is a metric group token, and each value is the description perf can display for that token. Examples include broad groups such as `Frontend`, `Backend`, `MemoryBound`, `Retire`, and `Summary`; topdown level groups such as `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group`; and 69 `tma_`-prefixed groups such as `tma_frontend_bound_group`, `tma_fetch_latency_group`, `tma_memory_bound_group`, and `tma_store_stlb_miss_group`.

## Control flow
Perf consumes this file as annotation metadata for metric discovery. Metric definitions in the Meteor Lake metric JSON files reference group tokens through their `MetricGroup` fields. When perf lists or organizes metrics, it can look up matching tokens here and show the corresponding description. No counters are programmed from this file because it contains no `EventName`, `EventCode`, `UMask`, `MetricName`, or `MetricExpr` fields.

## Dependencies
The file depends on exact string agreement with the group tokens used by Meteor Lake metrics. Most values identify the source taxonomy as the Top-down Microarchitecture Analysis metrics spreadsheet, while selected values describe formal topdown breakdown levels or category-specific contributing metrics. The mapping also depends on perf's metric-group parser treating this object shape differently from raw event arrays.

## Integration points
This is the grouping companion to Meteor Lake metric definitions and raw event files such as `frontend.json` and `memory.json`. It gives perf a user-facing vocabulary for filtering and displaying metrics by domains like frontend, memory, branch misprediction, machine clears, ports utilization, and TMA hierarchy levels. It also bridges older group names such as `Mem`, `Mem_Exec`, and `Load_Store_Miss` with newer `tma_*_group` names that categorize derived metrics.

## Risks
String drift is the primary risk: if a metric references a group token not present here, perf can still compute the metric but will lose the curated description for that group. Conversely, unused keys here are harmless but can confuse users if they imply groups with no metrics. Tools that assume every PMU JSON file is an array of event records must special-case this object mapping. The mixture of legacy, issue-tag, and topdown names also means group names should not be normalized or case-folded.

## Test/build signals
Build signals are valid JSON object parsing and successful association of group descriptions with MetricGroup tokens during pmu-events generation. Runtime signals are `perf list --metrics` or equivalent metric listing commands showing descriptions for Meteor Lake groups such as `TopdownL1`, `Frontend`, `MemoryBound`, `tma_frontend_bound_group`, and `tma_memory_bound_group`.
