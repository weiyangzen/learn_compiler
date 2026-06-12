# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/pipeline.json

## Purpose

`pipeline.json` is the AMD Zen 5 perf metric table for pipeline metrics. It contains 14 derived metric definitions covering top-down dispatch-slot formulas for frontend bound, bad speculation, backend bound, SMT contention, retiring, and L2 breakdown categories.

Unlike the raw event tables, this file defines formulas that perf evaluates after collecting counters. It gives users named analysis views for high-level pipeline bottleneck analysis without requiring them to write each low-level counter expression manually.

## Important APIs/data structures

- Top-level structure: a JSON array of 14 metric objects.
- Observed keys: `BriefDescription`, `MetricExpr`, `MetricGroup`, `MetricName`, `ScaleUnit`.
- Public metric names live in `MetricName`; representative metrics are `total_dispatch_slots`, `frontend_bound`, `bad_speculation`, `backend_bound`, `smt_contention`, `retiring`.
- `MetricExpr` is the dependency graph: it references raw events, generic perf events, constants, helper functions, and sometimes other metrics.
- Expression characteristics: 13 formulas use `d_ratio(...)`, 0 mention `instructions`, and 7 mention slot or dispatch concepts.
- Metric groups: `PipelineL1` (5), `PipelineL2;frontend_bound_group` (2), `PipelineL2;bad_speculation_group` (2), `PipelineL2;backend_bound_group` (2), `PipelineL2;retiring_group` (2), `<none>` (1).
- Unit distribution: `<none>` (14). Scale units: `100%slots` (10), `100%ops` (3), `1slots` (1).

## Control flow

The file has no imperative control flow. Perf's metric pipeline supplies execution: parse JSON, index each `MetricName`, parse `MetricExpr` when the metric or group is requested, schedule referenced counters, collect counts, evaluate the expression, and scale the result for display.

Formula dependencies create an implicit evaluation graph. For example, pipeline formulas derive percentages from `total_dispatch_slots`, while recommended metrics combine raw cache, branch, TLB, memory-controller, and fabric counters into user-facing rates or bandwidth values.

## Dependencies

- Perf metric-expression parser and evaluator, including arithmetic and helper functions such as `d_ratio(...)` where used.
- Raw event aliases from sibling `tools/perf/pmu-events/arch/x86/amdzen5` JSON files referenced by `MetricExpr`.
- Generic perf events such as `instructions`, cycles, or time/duration values when formulas reference them.
- Metric grouping and scale metadata used by `perf list --metrics` and `perf stat -M` display paths.

## Integration points

This file sits above the raw Zen PMU event tables. Its integration contract is the set of public `MetricName` values, the `MetricGroup` taxonomy, and the exact raw event aliases referenced in `MetricExpr`.

Users reach these definitions through `perf list --metrics`, metric groups, and `perf stat -M <metric>`. Dashboards or scripts can also depend on group names such as pipeline, branch, cache, memory, TLB, or floating-point groups, so grouping metadata affects discoverability even though it is not executable code.

## Risks

- Metric formulas are string APIs; unresolved event aliases or renamed metrics break expression resolution even when JSON syntax is valid.
- Ratios and percentages depend on denominator events being available, nonzero, and collected without misleading multiplexing.
- Every formula is string-coupled to raw event aliases from sibling JSON files.
- Changing `total_dispatch_slots` changes the denominator for the top-down percentages.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/pipeline.json` should report 14.
- JSON parsing with `jq empty` should succeed.
- Perf tools metric generation should parse every `MetricExpr` and resolve referenced event and metric names for the matching CPU model.
- Schema review should confirm every object keeps `MetricName`, `MetricExpr`, `BriefDescription`, and `ScaleUnit`; group distribution currently includes `PipelineL1` (5), `PipelineL2;frontend_bound_group` (2), `PipelineL2;bad_speculation_group` (2), `PipelineL2;backend_bound_group` (2), `PipelineL2;retiring_group` (2), `<none>` (1).
- Runtime smoke testing on matching AMD Zen 5 hardware should show representative metrics such as `total_dispatch_slots`, `frontend_bound`, `bad_speculation`, `backend_bound`, `smt_contention`, `retiring` in `perf list --metrics` and resolve them with `perf stat -M <metric>`.
