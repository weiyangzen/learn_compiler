# Research: sources/linux/tools/perf/util/values.c

## Purpose
Aggregates read-format counter values by PID/TID and evsel and prints pretty or raw tables.

## Important APIs/Data Structures
- Primary symbols visible in this file: evsel, perf_read_values, perf_read_values_init(), perf_read_values_destroy(), perf_read_values__enlarge_threads(), perf_read_values__findnew_thread(), perf_read_values__enlarge_counters(), perf_read_values__findnew_counter(), perf_read_values_add_value(), perf_read_values__display_pretty(), perf_read_values__display_raw(), perf_read_values_display().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Initialization allocates thread and counter arrays, add_value finds or creates row/column entries and accumulates counts, display computes widths and emits tables, and destroy frees nested arrays.

## Dependencies
- Direct includes observed in the file: <inttypes.h>, <stdio.h>, <stdlib.h>, <string.h>, <errno.h>, <linux/zalloc.h>, "values.h", "debug.h", "evsel.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by perf read/stat-style output paths that collect per-thread counter values.

## Risks
Realloc failure handling can lose newly allocated blocks, raw display lacks an explicit newline per row in this snapshot, and evsel pointer identity defines columns.

## Test/Build Signals
- Add values across many threads/counters to force growth, verify accumulation, destroy after partial initialization, and compare pretty/raw formatting.
