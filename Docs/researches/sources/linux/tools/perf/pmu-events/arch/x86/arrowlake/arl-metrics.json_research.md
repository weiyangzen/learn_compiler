# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/arl-metrics.json

## Purpose

This file defines Arrow Lake derived metrics for perf's x86 PMU event system. It is a large JSON metric catalog with 337 records covering package/core C-state residency, SMI accounting, top-down microarchitecture analysis, bottleneck summaries, branch behavior, frontend and backend breakdowns, cache/memory/TLB behavior, floating-point throughput, instruction mix, system utilization, and hybrid-core-specific diagnostics.

The file is a metric definition layer, not executable code or raw event encoding. It converts Arrow Lake core, Atom, MSR, and cstate event counts into named formulas that perf can list, schedule, evaluate, threshold, and group.

## Important APIs and Data Structures

The top-level data structure is a JSON array of metric objects. Fields observed in this file are:

- `MetricName`: user-visible metric identifier, present on all 337 records.
- `BriefDescription`: short metric description, present on all records.
- `MetricExpr`: perf metric expression string, present on all records.
- `MetricGroup`: semicolon-delimited discovery groups, present on 292 records.
- `Unit`: PMU unit selector, present on 327 records; 91 metrics target `cpu_atom`, 236 target `cpu_core`, and 10 omit `Unit`.
- `ScaleUnit`: display scaling, present on 149 records.
- `MetricThreshold`: threshold expression for highlighting bottlenecks, present on 191 records.
- `PublicDescription`: longer explanatory text, present on 113 records.
- `MetricgroupNoGroup`: grouping visibility control, present on 22 records.
- `DefaultMetricgroupName`: default group naming metadata, present on 8 records.
- `MetricConstraint`: scheduling/display constraints, present on 6 records.

`MetricExpr` strings use perf's expression language: arithmetic, ternary conditionals, event references such as `cpu_core@INST_RETIRED.ANY@`, escaped event names such as `cpu_core@topdown\\-retiring@`, MSR references such as `msr@tsc@`, cstate references such as `cstate_pkg@c10\\-residency@`, constants, and dependencies on other metrics such as `tma_backend_bound` or `tma_fetch_latency`.

## Control Flow

This file has declarative control flow through metric dependency evaluation:

1. Perf imports the Arrow Lake metric catalog from the x86 PMU event hierarchy.
2. Metrics are registered by `MetricName`, group tags, and unit selectors.
3. When requested, perf parses `MetricExpr` and recursively resolves referenced raw events and derived metrics.
4. The scheduler maps event references to `cpu_core`, `cpu_atom`, MSR, or cstate PMUs as required by `Unit` and expression contents.
5. After sampling, perf evaluates formulas, applies scale units, and can evaluate `MetricThreshold` expressions to identify likely bottlenecks.

The file begins with unitless package/core residency and SMI metrics, then defines Atom top-down metrics, followed by many Core top-down and supporting information metrics. Later records include hierarchical bottleneck views and detailed frontend, backend, memory, branch, FLOPS, and system-utilization breakdowns.

## Dependencies

The file depends on Arrow Lake raw event availability for both hybrid PMU classes:

- `cpu_atom` events such as `TOPDOWN_BE_BOUND.*`, `TOPDOWN_FE_BOUND.*`, `TOPDOWN_BAD_SPECULATION.*`, `TOPDOWN_RETIRING.*`, `CPU_CLK_UNHALTED.CORE`, `INST_RETIRED.ANY`, `FP_*`, `MEM_*`, `LD_HEAD.*`, and branch-retired events.
- `cpu_core` events such as `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `topdown-*`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_INST_RETIRED.*`, `FRONTEND_RETIRED.*`, `IDQ.*`, `UOPS_*`, `DTLB_*`, `ITLB_*`, `FP_ARITH_OPS_RETIRED.*`, `EXE_ACTIVITY.*`, and offcore/memory events.
- MSR and cstate PMUs for `msr@tsc@`, `msr@aperf@`, `msr@smi@`, `cstate_core@...@`, and `cstate_pkg@...@`.

It also depends on perf's metric parser supporting cross-metric references and threshold expressions. Many top-down metrics build on earlier metrics, so names like `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`, `tma_memory_bound`, and related group metrics are part of the local dependency graph.

## Integration Points

The file integrates with perf through metric names, semicolon-separated metric groups, PMU `Unit` selectors, and threshold metadata. The group strings map metrics into perf list/filter categories such as `Default`, `TopdownL1`, `TopdownL2`, `TopdownL3`, `TopdownL4`, `TopdownL5`, `Power`, `Flops`, `Mem`, `MemoryBW`, `MemoryLat`, `Branches`, `Frontend`, `Backend`, `HPC`, and many `tma_*_group` categories.

Hybrid integration is central. Atom metrics use `Unit: "cpu_atom"` and formulas with Atom PMU events; Core metrics use `Unit: "cpu_core"` and formulas with Core PMU events. The 10 records without `Unit` cover package/core C-state residency and SMI metrics that rely on cstate/MSR PMUs instead of a single core PMU type.

The threshold and default-group metadata provide integration with perf's top-down analysis UX. `MetricThreshold` records encode bottleneck heuristics, while `MetricgroupNoGroup` and `DefaultMetricgroupName` control how selected top-down levels appear in grouped output.

## Risks

The largest risk is hybrid-core ambiguity. Several metric names appear in both Atom and Core sections, but formulas and event names differ by `Unit`. Any loader, generator, or consumer that ignores `Unit` can conflate `cpu_atom` and `cpu_core` semantics.

Formula dependency cycles or unresolved metric references are possible risk points because many `MetricExpr` values depend on other derived `tma_*` metrics rather than only raw events. A rename in one record can break later records even when the JSON remains syntactically valid.

Scheduling constraints matter. Six records carry `MetricConstraint` values such as `NO_GROUP_EVENTS`, `NO_GROUP_EVENTS_NMI`, and `NO_THRESHOLD_AND_NMI`; consumers that ignore these constraints may request unsupported event groupings or threshold behavior.

Many ratios divide by retired instructions, clock counts, top-down slots, event totals, or MSR counters. The file uses some conditional expressions, such as the SMI cycle formula, but many formulas rely on nonzero denominators. Very small workloads, multiplexing, unsupported events, or unavailable PMUs can produce noisy, zero, or missing metrics.

Escaping is another risk. Event names include escaped hyphens and escaped commas inside `MetricExpr` strings, so any transformation of this JSON must preserve backslashes exactly.

## Test and Build Signals

This file is valid JSON and can be parsed as a 337-element array. A focused validation signal is:

```sh
jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/arl-metrics.json
```

Expected result from this research pass: `337`.

Additional useful checks are to count `Unit` coverage, validate that all `MetricExpr` event names resolve in the Arrow Lake event set, and run perf's PMU events generation path so expression parsing catches syntax, escaping, or reference errors. Runtime smoke tests should include metric listing for Arrow Lake groups, one C-state metric, one SMI metric, one Atom top-down metric on an Atom PMU, and one Core top-down metric on a Core PMU, with attention to unsupported-PMU behavior on non-Arrow-Lake systems.
