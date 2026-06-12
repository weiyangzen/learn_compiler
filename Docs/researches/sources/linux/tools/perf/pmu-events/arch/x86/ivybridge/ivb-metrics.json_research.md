# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/ivb-metrics.json

## Purpose
This JSON file defines 131 Ivy Bridge derived metrics for perf. It includes power and residency percentages, SMI metrics, uncore frequency, top-down microarchitecture analysis levels, memory and cache derived metrics, frontend and backend bottleneck metrics, instruction mix metrics, system utilization metrics, and floating-point throughput indicators.

## Important APIs/data structures
The file is a JSON array of metric objects. Important fields are `MetricName`, `MetricExpr`, `MetricGroup`, `ScaleUnit`, `BriefDescription`, `PublicDescription`, `MetricThreshold`, `MetricConstraint`, and `MetricgroupNoGroup`. `MetricExpr` strings reference raw event names, MSR pseudo-events, constants, topology variables such as `#SMT_on` and `#num_dies`, and other metric names such as `tma_backend_bound` or `tma_info_thread_slots`.

## Control flow
The file itself has no procedural control flow, but each `MetricExpr` encodes an expression tree evaluated by perf's metric engine. Evaluation flows from raw events and pseudo-events into base metrics, then into dependent metrics such as top-down L1 through L6 categories. Conditional expressions appear in metrics such as `smi_cycles`, and constraints such as `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT` influence how perf schedules or groups the referenced events.

## Dependencies
The metrics depend on the Ivy Bridge raw event files in this directory and on perf's metric expression parser. Many formulas reference events from cache, frontend, memory, floating-point, pipeline, and virtual-memory domains, plus MSR events such as `msr@tsc@`, `msr@aperf@`, and `msr@smi@`. The metric groups depend on names described by `metricgroups.json`.

## Integration points
This file is the Ivy Bridge derived-metric layer used by `perf stat -M` and related metric reporting. It connects raw PMU event definitions to higher-level categories such as `TopdownL1`, `TopdownL2`, `MemoryBound`, `FetchLat`, `Power`, `SoC`, and `smi`. Its `MetricGroup` values integrate with group discovery and filtering in perf's metric list output.

## Risks
Metric expressions are fragile because a typo in any referenced event or metric name breaks evaluation even when this JSON parses successfully. Many formulas divide by clocks, slots, or event sums, so zero-denominator handling depends on perf's expression semantics. Constraints matter: ignoring `MetricConstraint` can produce invalid grouped measurements, especially under SMT or with mutually constrained events. The top-down hierarchy also has overlapping categories, so the metrics should be interpreted as perf's model-specific formulas rather than independent hardware counters.

## Test/build signals
Build-time signals include valid JSON, successful metric expression parsing, and no unresolved event or metric references during perf metric generation. Runtime signals include `perf list --metrics` showing Ivy Bridge metrics and `perf stat -M tma_backend_bound,tma_frontend_bound,tma_retiring,tma_bad_speculation` producing values on Ivy Bridge. Additional smoke tests should cover non-topdown metrics such as `C2_Pkg_Residency`, `smi_num`, and `UNCORE_FREQ` where the required pseudo-events are present.
