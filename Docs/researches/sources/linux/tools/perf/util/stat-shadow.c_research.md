# Research: sources/linux/tools/perf/util/stat-shadow.c

## Purpose

`stat-shadow.c` computes and prints derived `perf stat` metrics from raw event counts. It prepares expression contexts, evaluates metric expressions, applies units and thresholds, and coordinates metricgroup display.

## Important APIs and Data Structures

Public APIs include `perf_stat__print_shadow_stats()`, `perf_stat__print_shadow_stats_metricgroup()`, `perf_stat__skip_metric_event()`, and `test_generic_metric()`. Important private routines are `prepare_metric()`, `generic_metric()`, `tool_pmu__is_time_event()`, and `perf_stat__print_metricgroup_header()`. It consumes `struct metric_expr`, `struct metric_event`, `struct expr_parse_ctx`, and `struct perf_stat_output_ctx`.

## Control Flow

Metric printing looks up metric expressions associated with an evsel, prepares an expression context by adding each source event value at the requested aggregation index, adds referenced metrics, evaluates the expression, converts units, classifies optional threshold expressions, and emits the value through output callbacks supplied by `stat-display.c`. Default metricgroups can be printed in pieces: `perf_stat__print_shadow_stats_metricgroup()` returns the next expression pointer when another default group sharing the same event should be printed on a following line.

## Dependencies

The file depends on evsel/evlist state, stat data, color classification, PMU unit scaling, expression parsing, metricgroup lookup, cgroups, units, iostat, hashmap support, and tool PMU event classification.

## Integration Points

`stat-display.c` calls this file while printing each counter row. Metric definitions and grouping come from metricgroup infrastructure, while raw values come from `perf_stat_evsel` aggregation data filled by `stat.c`. Tool time events are normalized to seconds here before expression evaluation.

## Risks

Missing or unsupported events are represented as `NAN`, which expression code and output code must tolerate. Tool PMU time events are assumed to live at CPU0's aggregation index. Uncore PMU metric leaders can require remapping source stats to a peer evsel. Static tracking of the last metricgroup header affects repeated output ordering. Threshold expressions are interpreted as zero good, nonzero bad.

## Test and Build Signals

Signals include metric expression tests through `test_generic_metric()`, `perf stat -M` runs with default and non-default metricgroups, unsupported metric events, uncore and hybrid PMU metrics, tool time metrics, unit scaling, threshold coloring, and output callback coverage for standard, CSV, JSON, and metric-only modes.
