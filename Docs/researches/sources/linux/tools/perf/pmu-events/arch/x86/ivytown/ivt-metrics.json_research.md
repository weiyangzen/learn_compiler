# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/ivt-metrics.json

## Purpose

This file defines Ivytown derived perf metrics. The 137 metric descriptors cover power residency, uncore frequency, SMI accounting, top-down microarchitecture analysis, branch speculation, frontend delivery, memory hierarchy, offcore latency/bandwidth, floating-point arithmetic, port utilization, and store/load bottlenecks.

## Important APIs/Data Structures

The file is a JSON array of metric descriptors rather than raw events. Entries use `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, and sometimes `PublicDescription`, `ScaleUnit`, `MetricThreshold`, `MetricConstraint`, and `MetricgroupNoGroup`. Expressions reference raw aliases such as `UOPS_*`, `BR_MISP_RETIRED.*`, `BACLEARS.ANY`, `MEM_LOAD_UOPS_*`, `OFFCORE_RESPONSE.*`, MSR events such as `msr@aperf@`, and synthetic terms such as `tma_info_thread_slots`.

## Control Flow

Perf loads these formulas as metric definitions. Runtime evaluation starts with a user selecting a metric or group, then perf resolves each referenced event or helper term, schedules the needed counters, collects counts, and evaluates `MetricExpr` formulas. Some metrics compose other metrics, such as `tma_backend_bound` deriving from frontend, bad-speculation, and retiring components.

## Dependencies

The metrics depend on the Ivytown event files for pipeline, frontend, cache, memory, floating-point, and power/MSR aliases. They also depend on perf's metric expression language, top-down helper variables, scale units, and group metadata. Metric groups must remain consistent with `metricgroups.json` descriptions.

## Integration Points

These metrics integrate with `perf stat -M`, group-based metric listing, top-down analysis output, and higher-level performance triage workflows. They are the bridge from raw PMU events to user-facing categories such as `TopdownL1`, `TopdownL4`, `MemoryBound`, `FetchLat`, `PortsUtil`, `Power`, `SoC`, and `HPC`.

## Risks

Formula correctness depends on every referenced event alias existing and carrying the expected semantics. Some formulas use conditional expressions, helper variables, and constants that are model-specific. Scheduling many referenced events may exceed counter capacity and cause multiplexing. Metrics that compose other metrics can amplify errors if an upstream metric is unavailable or miscomputed.

## Test/Build Signals

Signals include JSON validation, successful metric parser evaluation, generated metric tables, `perf list --metrics` visibility, and `perf stat -M` runs that can resolve representative groups such as power residency, top-down level metrics, frontend-bound, memory-bound, FP arithmetic, and offcore latency metrics without missing-event errors.
