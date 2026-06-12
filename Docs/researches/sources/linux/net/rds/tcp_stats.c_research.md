# Research: sources/linux/net/rds/tcp_stats.c

## Purpose
This file defines and exports per-CPU statistics for the RDS TCP transport. It supplies TCP-specific counter names and aggregation logic to the global RDS transport stats interface.

## Important APIs and Data Structures
- `DEFINE_PER_CPU(struct rds_tcp_statistics, rds_tcp_stats)` stores per-CPU TCP transport counters.
- `rds_tcp_stat_names[]` maps fields such as `tcp_data_ready_calls`, `tcp_write_space_calls`, and `tcp_sndbuf_full` to exported names.
- `rds_tcp_stats_info_copy()` aggregates counters and copies them through the generic RDS stats copy helper.

## Control Flow
When the RDS transport stats aggregator calls `rds_tcp_stats_info_copy()`, the function first checks whether the caller has space for all TCP counters. If so, it sums each CPU's `struct rds_tcp_statistics` fields into a local aggregate and uses `rds_stats_info_copy()` to emit name/value entries. It always returns the number of TCP counter entries, even if no copy occurred due to insufficient space.

## Dependencies
The file depends on Linux per-CPU APIs, RDS stats helper `rds_stats_info_copy()` from `stats.c`, and shared declarations in `tcp.h`.

## Integration Points
`rds_tcp_transport.stats_info_copy` points to this function. TCP callback and send paths increment these counters with `rds_tcp_stats_inc()`, which is defined in `tcp.h`.

## Risks
The counter-name array must remain synchronized with `struct rds_tcp_statistics`. Like the core stats file, aggregation is a live snapshot and not a transactionally frozen view. Returning the full count while copying only when space is available depends on callers respecting the RDS info sizing convention.

## Test and Build Signals
Build signals include successful linkage of `rds_tcp_stats` and `rds_stats_info_copy()`. Runtime signals include TCP-specific counters appearing after core RDS counters and incrementing during data-ready, write-space, and send-buffer-full scenarios.
