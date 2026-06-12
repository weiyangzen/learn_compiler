# Research: sources/linux/tools/perf/util/stat.c

## Purpose

`stat.c` owns the core accounting path for `perf stat`: allocation and reset of per-event statistics, processing raw counter values into aggregation buckets, merging aliases, handling per-package/per-core behavior, importing stat events from perf.data, and printing stat records for diagnostics.

## Important APIs and Data Structures

Public APIs include `update_stats()`, `avg_stats()`, `stddev_stats()`, `rel_stddev_stats()`, `evlist__alloc_stats()`, `evlist__free_stats()`, reset/copy helpers, `evlist__alloc_aggr_stats()`, `perf_stat_process_counter()`, `perf_stat_merge_counters()`, `perf_stat_process_percore()`, `perf_event__process_stat_event()`, and stat event fprintf helpers. Important data structures are `struct stats`, `struct perf_stat_evsel`, `struct perf_stat_aggr`, `struct perf_counts`, and package de-duplication hash keys.

## Control Flow

Allocation attaches `struct perf_stat_evsel` and counts storage to each evsel, optionally including previous raw counts for interval deltas. Processing walks every thread and CPU count, checks per-package duplicate suppression, computes deltas unless snapshot mode is active, scales counts, and accumulates them into either thread aggregation or CPU-topology aggregation buckets. Global aggregation updates repeated-run statistics. After processing, alias and hybrid merging can combine matching events, and per-core processing can copy core totals back to all CPUs in a core.

## Dependencies

The file depends on counts, CPU maps, thread maps, evlist/evsel, session/header stat event structures, target metadata, debug output, Linux error/zalloc helpers, hashmap support, and math functions.

## Integration Points

This file feeds `stat-display.c` by populating `evsel->stats->aggr` and repeated-run statistics. It interacts with evsel read paths through `evsel__compute_deltas()`, `perf_counts_values__scale()`, and counts allocation. It also integrates with perf.data stat records by resolving event ids to evsels and storing values in the correct CPU/thread slot.

## Risks

Aggregation correctness depends on `config->aggr_map` and `aggr_get_id` matching the evsel CPU map. Failed counts zero an entire aggregation bucket for consistent interval output. Per-package suppression allocates hash keys that are owned by the hashmap. `evsel__copy_prev_raw_counts()` assumes previous raw counts exist. Alias merging requires matching aggregation sizes and careful handling of hybrid PMUs.

## Test and Build Signals

Signals include allocation/free/reset leak checks, interval delta tests, global repeated-run standard deviation, per-thread/system-wide zero suppression, per-package events, per-core events, alias and hybrid merge scenarios, perf.data stat event replay, and builds with hashmap, CPU topology, and thread-map support.
