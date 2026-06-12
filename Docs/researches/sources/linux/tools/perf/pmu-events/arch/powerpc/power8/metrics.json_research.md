# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/metrics.json

## Purpose

This file defines derived perf metrics for the POWER8 PMU event table. Unlike the neighboring event JSON files, it does not map raw event names to hardware encodings. Instead, each array element gives perf a named formula that combines raw `PM_*` counters into higher-level ratios, percentages, CPI components, latencies, hit rates, and memory-source breakdowns.

The file contains 385 metric records. Its primary role is to make POWER8 analysis usable from perf tooling without requiring users to manually compose long arithmetic expressions over raw counters.

## Important APIs/data structures

Each record is a JSON object using the perf PMU metric schema:

- `MetricName`: stable user-facing metric identifier, such as `branch_mispredict_rate_percent`, `lsu_stall_dcache_miss_cpi`, `l1_ld_hit_ratio`, or `store_latency`.
- `MetricExpr`: arithmetic expression over raw event names and constants. Expressions use counter symbols such as `PM_BR_MPRED_CMPL`, `PM_RUN_INST_CMPL`, `PM_CMPLU_STALL_LSU`, `PM_DATA_FROM_L2`, and `PM_LD_CMPL`.
- `MetricGroup`: perf grouping label used to organize metrics. Present groups include `branch_prediction`, `bus_stats`, `cpi_breakdown`, `dl1_reloads_percent_per_inst`, `dl1_reloads_percent_per_ref`, `estimated_dcache_miss_cpi`, `general`, `instruction_misses_percent_per_inst`, `instruction_mix`, `instruction_stats_percent_per_ref`, `l2_stats`, `latency`, `lsu_rejects`, `memory`, `pteg_reloads_percent_per_inst`, `pteg_reloads_percent_per_ref`, and `translation`; 64 records have a null group.
- `BriefDescription`: short human explanation of the derived metric.

The formulas encode common metric shapes: event-per-instruction rates using `PM_RUN_INST_CMPL`, percentages with `* 100`, CPI terms using stalls divided by completed instructions, and load-hit or reload-source ratios using load and data-source events.

## Control flow

There is no executable control flow in this file. Runtime behavior is data-driven:

1. perf's PMU event tooling reads the POWER8 JSON data for the selected CPU model.
2. Metric records are loaded as named metric definitions.
3. When a user requests a metric or metric group, perf resolves each `MetricExpr` symbol to raw events available in the POWER8 event table.
4. perf programs the needed counters, collects samples or counts, evaluates the arithmetic expression, and reports the derived value under `MetricName`.

The effective dependency order is from `MetricExpr` to raw events: a metric is usable only when all referenced `PM_*` events are known and schedulable.

## Dependencies

The file depends on raw POWER8 event definitions in the same PMU event set. Many referenced symbols are provided by neighboring files, including branch, LSU, completion, memory-source, translation, L2/L3, and run-state events. Examples visible in the formulas include `PM_BR_BC_8_CONV`, `PM_BRU_FIN`, `PM_BR_MPRED_CMPL`, `PM_RUN_INST_CMPL`, `PM_CMPLU_STALL_*`, `PM_GCT_NOSLOT_*`, `PM_LD_CMPL`, and many `PM_DATA_FROM_*` and `PM_*PTEG_FROM_*` counters.

The expressions also depend on perf's metric expression parser supporting arithmetic, parentheses, null `MetricGroup` handling, and event-name symbol resolution.

## Integration points

This file integrates with Linux perf through the generated PMU events database for `tools/perf/pmu-events`. It belongs to the `arch/powerpc/power8` event set, so it should be selected only for compatible POWER8 systems.

Key integration surfaces are:

- `perf list` style display of metric names, groups, and descriptions.
- `perf stat -M` style evaluation of named POWER8 metrics.
- Cross-file symbol resolution from metric formulas to raw event records in the POWER8 directory.
- User workflows that group metrics by `MetricGroup`, especially CPI breakdown, memory hierarchy analysis, branch prediction, instruction mix, and translation behavior.

## Risks

The most important risk is formula drift from raw event names. If any referenced `PM_*` event is renamed, removed, or moved out of the POWER8 event set, the metric can fail to resolve. Another risk is divide-by-zero behavior for sparse workloads, because many formulas divide by completed instructions, completed branches, loads, references, or prediction counts.

Some formulas derive residual "other" categories by subtracting named subcomponents from totals. Those metrics are sensitive to counter overlap, multiplexing error, and architectural interpretation of whether subevents are mutually exclusive. There are also typographical issues in descriptions, but those are documentation-quality risks rather than parser risks unless tooling starts validating prose.

Because metric expressions can reference many counters, some metrics may be difficult to schedule simultaneously on limited hardware counters and may require perf multiplexing. Multiplexing can make percentages and CPI breakdowns noisier.

## Test/build signals

Useful validation signals for this file are:

- JSON syntax validation succeeds for the top-level array and all metric records.
- perf's PMU event generation accepts `MetricName`, `MetricExpr`, `MetricGroup`, and `BriefDescription` fields without schema errors.
- every `PM_*` token in `MetricExpr` resolves to a POWER8 raw event or another supported perf symbol.
- `perf list` on a POWER8-capable build shows the metric names and groups.
- representative `perf stat -M` runs can evaluate branch prediction, CPI breakdown, memory, and translation metrics without unresolved-event errors.
