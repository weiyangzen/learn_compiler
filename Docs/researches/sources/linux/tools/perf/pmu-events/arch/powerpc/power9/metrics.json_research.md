# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/metrics.json

## Purpose

This file defines 318 derived POWER9 perf metrics. Unlike raw event files, it does not provide PMU event codes. Instead, it gives named formulas that combine raw events and other metrics into ratios, CPI breakdowns, locality percentages, reload-source shares, latency estimates, branch prediction rates, translation metrics, memory metrics, and general instruction statistics.

## Important APIs/Data Structures

The top-level data structure is a JSON array of metric descriptor objects. The common keys are `MetricExpr`, `MetricGroup`, `MetricName`, and sometimes `BriefDescription`.

`MetricName` is the public metric identifier. `MetricExpr` is the expression evaluated by perf, using raw PMU event names such as `PM_BR_MPRED_CMPL` and `PM_RUN_INST_CMPL`, plus previously defined metric names such as `dfu_stall_cpi` and `dmiss_non_local_stall_cpi`. `MetricGroup` classifies metrics into groups including `branch_prediction`, `cpi_breakdown`, `general`, `latency`, `memory`, `translation`, `l2_stats`, and multiple reload-source percentage groups.

The file also includes 39 metrics without `MetricGroup`. Consumers should support missing groups rather than treating them as malformed records.

## Control Flow

The file is declarative but has expression dependency flow. Perf or a metric parser loads the array, indexes each metric by `MetricName`, parses `MetricExpr`, resolves referenced raw events and referenced metric names, and evaluates formulas from sampled counter values.

Some metrics are direct divisions of raw events, such as branch misprediction percentages. Others are composed from earlier metric names, such as `dfu_other_stall_cpi` subtracting `dflong_stall_cpi` from `dfu_stall_cpi`. This means expression resolution must handle metric-to-metric dependencies and detect unresolved names or cycles.

## Dependencies

This file depends on raw POWER9 event names being defined elsewhere in the POWER9 PMU event set. Examples include `PM_BR_MPRED_CMPL`, `PM_BR_PRED`, `PM_CMPLU_STALL_DFU`, `PM_RUN_INST_CMPL`, and many `PM_DATA_FROM_*`, `PM_INST_FROM_*`, and `PM_DPTEG_FROM_*` events.

It also depends on perf's metric expression language supporting arithmetic operators, percentages, metric references, and event-name references. Because some records omit `BriefDescription` or `MetricGroup`, consumers need schema tolerance.

## Integration Points

The file is the main POWER9 integration point for high-level perf metrics. It turns low-level event counters into user-facing diagnostics for branch prediction, CPI decomposition, instruction cache misses, data cache reloads, memory locality, translation reloads, LSU rejects, prefetch behavior, and latency estimates.

It integrates with all raw POWER9 event JSON files through symbolic event names. It also integrates with perf commands that display metric groups or compute derived metrics during measurement.

## Risks

Metric expressions can fail if any referenced event name is missing, renamed, or categorized in a file that is not available for the current PMU. Metric-to-metric references add another failure mode: an expression may parse but evaluate incorrectly if a dependency metric changes meaning.

Many formulas divide by event counts such as completed instructions, branch predictions, or reload totals. Runtime zero denominators are a practical risk and must be handled by the metric evaluator.

The file contains metrics without `MetricGroup` and records with no `BriefDescription`, so documentation and grouping tools should not require those fields.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 318 metric records. The discovered schema keys are `BriefDescription`, `MetricExpr`, `MetricGroup`, and `MetricName`.

Group counts observed from the file include 95 `cpi_breakdown` metrics, 18 `general` metrics, 18 `latency` metrics, 17 metrics each for several reload and translation percentage groups, 9 `memory` metrics, 7 `translation` metrics, 6 `branch_prediction` metrics, and 39 ungrouped metrics.

Validation should include JSON syntax checks, unique `MetricName` checks, expression parsing, raw event resolution, metric dependency resolution, cycle detection, and runtime checks for divide-by-zero behavior.
