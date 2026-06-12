# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/icl-metrics.json

## Purpose

This file defines Ice Lake client metric formulas for Linux `perf`. It contains 240 metric objects covering power residency, uncore frequency, SMI accounting, TSX ratios, and a large Top-down Microarchitecture Analysis hierarchy from L1 through deeper bottleneck breakdowns. It is the main derived-metric layer that turns raw PMU, MSR, cstate, and duration events into user-facing percentages, counts, and issue-oriented diagnostics.

## Important APIs/Data Structures

The top-level structure is a JSON array of metric records. Core keys are `MetricName`, `MetricExpr`, `MetricGroup`, and `BriefDescription`. Optional keys include `PublicDescription`, `MetricThreshold`, `MetricConstraint`, `DefaultMetricgroupName`, `MetricgroupNoGroup`, and `ScaleUnit`.

`MetricExpr` is the central data field. Expressions reference raw events such as `ASSISTS.ANY`, `BR_INST_RETIRED.ALL_BRANCHES`, `BR_MISP_RETIRED.ALL_BRANCHES`, `INT_MISC.CLEARS_COUNT`, `LD_BLOCKS_PARTIAL.ADDRESS_ALIAS`, `MACHINE_CLEARS.COUNT`, `RS_EVENTS.EMPTY_CYCLES`, and many `UOPS_*` events. They also reference generated or built-in symbols such as `topdown-be-bound`, `topdown-fe-bound`, `topdown-bad-spec`, `topdown-retiring`, `duration_time`, `#num_dies`, `msr@tsc@`, `msr@aperf@`, cstate pseudo-events, and previously defined `tma_*` metrics.

## Control Flow

Perf treats this file as declarative metric metadata. The parser loads the metric records, registers each `MetricName`, groups it using semicolon-delimited `MetricGroup` tags, and evaluates `MetricExpr` when a user selects a metric or group. The effective dependency graph is expression-driven: low-level information metrics and top-down L1 categories feed L2/L3/L4/L5 metrics, while bottleneck summary metrics combine multiple `tma_*` submetrics into issue-specific costs.

## Dependencies

The file depends on raw event definitions from the Ice Lake event JSON files in the same directory, including front-end, pipeline, memory, and other categories. It also depends on perf expression support for arithmetic, conditionals, escaped event names, `max`, event pseudo-syntax such as `msr@...@`, cstate event names, and special variables such as `#num_dies`. Group names depend on `metricgroups.json`, which documents names like `TopdownL1`, `TopdownL2`, `Frontend`, `MemoryBW`, `MemoryLat`, `BvMP`, and `tma_*_group`.

## Integration Points

This is the file that makes `perf stat -M` and metric-group views useful on Ice Lake. `DefaultMetricgroupName` and `MetricgroupNoGroup` affect default top-down display behavior. `MetricThreshold` fields provide diagnostic cutoffs for UI or reporting layers. `MetricConstraint` values such as `NO_GROUP_EVENTS` tell perf when formulas cannot be freely grouped with other events because of scheduling or semantic constraints.

## Risks

The formulas are tightly coupled to event names and to other metric names. A spelling change in an event file or a metric can break expression resolution. Several formulas divide by sums of submetrics; some use `max` guards while others do not, so zero denominators or unavailable events are important runtime risks. Escaped event names like `cstate_pkg@c10\\-residency@` and `topdown\\-be\\-bound` are syntax-sensitive. Because the file encodes a hierarchy, changing a foundational `tma_info_*` or L1 metric can affect many downstream metrics.

## Test/Build Signals

`jq` parses the file successfully as a 240-entry array. Strong validation signals include perf PMU-event generation, metric expression parser tests, `perf list --metrics` coverage for representative groups, and `perf stat -M TopdownL1` or related smoke tests on Ice Lake hardware. Dependency resolution tests should select a few formulas spanning power, SMI, front-end, memory, core, and TSX metrics.
