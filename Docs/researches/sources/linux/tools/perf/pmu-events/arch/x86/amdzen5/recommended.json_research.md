# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/recommended.json

## Purpose

`recommended.json` is the AMD Zen 5 perf metric table for recommended metrics. It contains 63 derived metric definitions covering curated branch, cache, TLB, bandwidth, instruction mix, floating-point, and utilization formulas.

Unlike the raw event tables, this file defines formulas that perf evaluates after collecting counters. It gives users named analysis views for common perf stat metric workflows without requiring them to write each low-level counter expression manually.

## Important APIs/data structures

- Top-level structure: a JSON array of 63 metric objects.
- Observed keys: `BriefDescription`, `MetricExpr`, `MetricGroup`, `MetricName`, `PerPkg`, `ScaleUnit`.
- Public metric names live in `MetricName`; representative metrics are `branch_misprediction_rate`, `all_data_cache_accesses_pti`, `all_l2_cache_accesses_pti`, `l2_cache_accesses_from_l1_ic_misses_pti`, `l2_cache_accesses_from_l1_dc_misses_pti`, `l2_cache_accesses_from_l2_hwpf_pti`.
- `MetricExpr` is the dependency graph: it references raw events, generic perf events, constants, helper functions, and sometimes other metrics.
- Expression characteristics: 9 formulas use `d_ratio(...)`, 29 mention `instructions`, and 2 mention slot or dispatch concepts.
- Metric groups: `data_fabric` (14), `l1_dcache` (12), `l2_cache` (12), `memory_controller` (9), `l3_cache` (5), `tlb` (5), `<none>` (4), `branch_prediction` (1).
- Unit distribution: `<none>` (63). Scale units: `1e3per_1k_instr` (29), `6.4e-5MB/s` (12), `<none>` (5), `100%` (5), `1ns` (3), `1per_memclk` (3).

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
- The formulas mix core, L2, L3, UMC, Data Fabric, and generic events, so event availability and aggregation scope vary.
- Ratios and bandwidth formulas depend on denominators, scale units, and package semantics.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/recommended.json` should report 63.
- JSON parsing with `jq empty` should succeed.
- Perf tools metric generation should parse every `MetricExpr` and resolve referenced event and metric names for the matching CPU model.
- Schema review should confirm every object keeps `MetricName`, `MetricExpr`, `BriefDescription`, and `ScaleUnit`; group distribution currently includes `data_fabric` (14), `l1_dcache` (12), `l2_cache` (12), `memory_controller` (9), `l3_cache` (5), `tlb` (5), `<none>` (4), `branch_prediction` (1).
- Runtime smoke testing on matching AMD Zen 5 hardware should show representative metrics such as `branch_misprediction_rate`, `all_data_cache_accesses_pti`, `all_l2_cache_accesses_pti`, `l2_cache_accesses_from_l1_ic_misses_pti`, `l2_cache_accesses_from_l1_dc_misses_pti`, `l2_cache_accesses_from_l2_hwpf_pti` in `perf list --metrics` and resolve them with `perf stat -M <metric>`.
