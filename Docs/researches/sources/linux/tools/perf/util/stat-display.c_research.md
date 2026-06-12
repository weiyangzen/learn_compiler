# Research: sources/linux/tools/perf/util/stat-display.c

## Purpose

`stat-display.c` formats and prints `perf stat` results. It handles standard, CSV, JSON, interval, summary, metric-only, cgroup, per-core, per-thread, global, and topology aggregation output.

## Important APIs and Data Structures

The public API is `evlist__print_counters()`. Important private structures and callbacks include `struct outstate`, `print_metric_t`, `new_line_t`, and `print_metricgroup_header_t` callback implementations for standard, CSV, JSON, and metric-only output. The file also defines metric threshold color/string mapping, aggregation header tables, counter value printers, header/footer printers, and aggregation-specific print helpers.

## Control Flow

`evlist__print_counters()` uniquifies event names, prepares interval timestamps, prints a header, dispatches by `config->aggr_mode`, and finally prints a footer and flushes output. Per-counter printing flows through `print_counter_aggrdata()`, which selects aggregation data, skips unsupported or zero-only rows, computes scaled values, and calls `printout()`. `printout()` chooses output callbacks, prints raw counter values when appropriate, invokes shadow metric printing, and appends noise and running/enabled percentages.

## Dependencies

The file depends on perf counts, evlist/evsel, stat configuration, color, target/top output, thread and CPU maps, cgroups, iostat, PMU discovery, tool PMU events, filesystem sysctl helpers, and string helpers.

## Integration Points

It is the final presentation layer for data prepared by `stat.c` and metric values computed by `stat-shadow.c`. It integrates with aggregation maps from CPU topology code, cgroup grouping from event selectors, iostat-specific printers, metricgroup headers, and NMI-watchdog diagnostics.

## Risks

Output behavior is highly conditional, so changes can easily regress one format while fixing another. JSON and CSV separators are manually emitted and depend on `outstate.first`. Skipping zero counters must preserve metric-only computation while hiding meaningless rows. Hybrid and uncore event merging relies on `first_wildcard_match` and PMU identity. Header cadence in interval mode is stateful.

## Test and Build Signals

Signals include `perf stat` output checks for standard, CSV, JSON, metric-only, interval, summary, repeated runs, cgroups, iostat, hybrid PMUs, unsupported events, and every aggregation mode. Build signals include successful compilation with PMU, cgroup, iostat, and sysctl helper dependencies.
