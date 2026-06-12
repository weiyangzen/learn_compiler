# Research: sources/linux/tools/perf/pmu-events/arch/arm64/sbsa.json

## Purpose
This file defines 4 Arm64 SBSA-style top-down performance metrics for perf. The metrics partition pipeline behavior into `frontend_bound`, `bad_speculation`, `retiring`, and `backend_bound` categories.

## Important APIs/data structures
The JSON array uses metric records rather than raw event records. Fields include `MetricName`, `MetricExpr`, `MetricGroup`, `DefaultMetricgroupName`, `ScaleUnit`, and `BriefDescription`. The metric expressions combine existing Arm64 PMU events into top-level percentages or ratios suitable for perf stat metric groups.

## Control flow
During generation, perf parses these metric objects and emits metric tables. At runtime, `perf stat -M` or default metric groups can expand a metric name into the referenced raw events, collect the counters, evaluate `MetricExpr`, and print the scaled value.

## Dependencies
The file depends on the referenced Arm64 event names being available on SBSA-compatible hardware and on perf's metric expression parser. It also depends on the convention that these four top-down categories are meaningful for the selected PMU.

## Integration points
This file integrates with Arm64 recommended events and vendor event tables by consuming their event aliases in metric expressions. It also integrates with perf's default metric-group display path through `DefaultMetricgroupName`, making these metrics visible as a compact performance summary.

## Risks
Metric correctness depends on denominator choices and event availability; unsupported component events can make a metric disappear or evaluate incorrectly. Top-down categories can be misleading if the target CPU's PMU semantics do not align with the SBSA assumptions encoded in the expressions.

## Test/build signals
Signals include JSON parsing, successful metric expression parsing, no unresolved event references in generated metric tables, and `perf stat -M frontend_bound,bad_speculation,retiring,backend_bound` accepting the metrics on suitable Arm64 systems.
