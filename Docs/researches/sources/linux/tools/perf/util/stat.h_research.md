# Research: sources/linux/tools/perf/util/stat.h

## Purpose

`stat.h` declares the shared data model and API surface for `perf stat` accounting, metric evaluation, and display.

## Important APIs and Data Structures

Important structures include `struct stats` for online mean/variance, `struct perf_stat_aggr` for one aggregation bucket, `struct perf_stat_evsel` for per-event stat storage, and `struct perf_stat_config` for user-visible and runtime stat options. `enum aggr_mode` selects aggregation strategy. Metric output uses `enum metric_threshold_classify`, `print_metric_t`, `new_line_t`, `print_metricgroup_header_t`, and `struct perf_stat_output_ctx`.

The header declares stats math helpers, shadow metric printers, evlist stat allocation/reset/copy functions, counter processing and merging functions, perf.data stat event processing/printing, `evlist__print_counters()`, and `test_generic_metric()`.

## Control Flow

Callers configure `struct perf_stat_config`, allocate stats for an evlist, read or replay counters, process each counter into aggregation buckets, optionally merge or post-process per-core data, and finally call `evlist__print_counters()` to display results. Shadow metric printing is callback-driven so display code controls the concrete output format.

## Dependencies

The header depends on Linux types, stdio, resource usage types, CPU map declarations, and count structures. It forward-declares evsel, evlist, perf tool/session, target, union perf_event, timespec, and metric expression types.

## Integration Points

This is the interface connecting perf stat command code, event reading, perf.data session replay, metric expression evaluation, CPU aggregation, cgroup/iostat display, and final output formatting.

## Risks

`perf_stat_config` is broad mutable shared state; adding fields requires auditing initialization sites. Aggregation arrays depend on `aggr_map->nr` sizing. Callback signatures must remain synchronized between `stat-display.c` and `stat-shadow.c`. `struct stats` uses double counters with u64 min/max, so callers must initialize through `init_stats()`.

## Test and Build Signals

Signals include all `perf stat` modes compiling after API changes, stat math unit tests, allocation/reset/free coverage, metric callback tests, perf.data replay, and output tests across aggregation, CSV, JSON, interval, metric-only, cgroup, iostat, and repeated-run modes.
