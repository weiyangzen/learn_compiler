# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/metricgroups.json

## Purpose
This JSON file defines human-readable Sapphire Rapids metric group descriptions. It is metadata for grouping perf metrics by analysis area, top-down hierarchy level, or issue category, rather than a list of PMU events.

## Important APIs/data structures
The file is a single JSON object with 143 key/value pairs. Keys are group names such as `Backend`, `Frontend`, `MemoryBound`, `TopdownL1`, `TopdownL6`, `tma_backend_bound_group`, `tma_fetch_latency_group`, `tma_mem_latency_group`, and `tma_issueBW`. Values are short descriptions, most commonly `Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet`, `Metrics for top-down breakdown at level N`, `Metrics contributing to ... category`, or `Metrics related by the issue $...`.

## Control flow
There is no procedural control flow. Perf's metric tooling loads this object as a lookup table from metric group identifier to display description. When a metric references a group name, perf can use this file to present a clearer grouping label and explanation in `perf list --details` or similar metric discovery output.

## Dependencies
The file depends on the metric group names used by sibling Sapphire Rapids metric definition files. It also depends on perf's expectation that `metricgroups.json` is an object mapping group names to strings, unlike the event JSON files in this directory that are arrays of objects.

## Integration points
The primary integration is with Sapphire Rapids metric files that assign `MetricGroup` values. It provides descriptions for broad groups such as `HPC`, `Pipeline`, `Mem`, `Power`, and `Summary`, and for Top-down Microarchitecture Analysis groups from level 1 through level 6. It also bridges older group names such as `Memory_BW` and generated-style names such as `tma_mem_bandwidth_group`.

## Risks
The main risk is name mismatch: if a metric uses a group key absent from this file, perf can still compute the metric but group help text or discovery output may be incomplete. Conversely, stale keys here can survive after metrics are removed and create misleading apparent coverage. Another risk is treating this file as an event array in tooling; its top-level object shape is intentionally different.

## Test/build signals
Build validation should parse the file as a JSON object and confirm all values are strings. Integration checks should compare metric group references from Sapphire Rapids metric files against these keys. Runtime signals include `perf list` or metric discovery output grouping Sapphire Rapids metrics under names like `TopdownL1`, `Frontend`, `MemoryBound`, and `tma_backend_bound_group` without missing-description warnings.
