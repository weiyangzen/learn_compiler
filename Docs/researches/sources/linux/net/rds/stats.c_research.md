# Research: sources/linux/net/rds/stats.c

## Purpose
This file owns the global per-CPU RDS statistics counters and exports them through the RDS info interface. It aggregates core RDS counters and then appends transport-specific counters supplied by registered transports.

## Important APIs and Data Structures
- `DEFINE_PER_CPU_SHARED_ALIGNED(struct rds_statistics, rds_stats)` provides cache-aligned global RDS counters.
- `rds_stat_names[]` maps `struct rds_statistics` fields to exported counter names.
- `rds_stats_info_copy()` copies name/value pairs into a `struct rds_info_iterator`.
- `rds_stats_info()` is the registered `RDS_INFO_COUNTERS` provider.
- `rds_stats_init()` and `rds_stats_exit()` register and deregister the info callback.

## Control Flow
When userspace requests RDS counters, `rds_stats_info()` first converts the requested byte length into a number of `struct rds_info_counter` entries. If there is enough room for core counters, it walks online CPUs and sums the raw `uint64_t` fields of each CPU's `rds_stats` into a local `struct rds_statistics`. It then copies counters with `rds_stats_info_copy()`. Regardless of available room for core counters, it calls `rds_trans_stats_info_copy()` so transports can report their own counter count and optionally copy values.

## Dependencies
The file depends on Linux per-CPU APIs, proc/info plumbing through `rds_info_register_func()`, and transport stats aggregation from `transport.c`. It assumes the field order of `struct rds_statistics` in `rds.h` matches `rds_stat_names[]`.

## Integration Points
RDS code throughout the subsystem increments `rds_stats` via macros declared in `rds.h`. The TCP transport contributes additional counters through `rds_tcp_stats_info_copy()`, reached indirectly from `rds_trans_stats_info_copy()`. Userspace sees the merged result through the `RDS_INFO_COUNTERS` information socket option.

## Risks
The name array and `struct rds_statistics` must stay in exact order and size correspondence; a missed update will mislabel counters. Aggregation reads per-CPU counters without freezing updates, so values are snapshots rather than strict atomic totals. The function treats insufficient buffer space by reporting sizes while copying less, so callers must handle the length protocol correctly.

## Test and Build Signals
Compile failures usually indicate drift between stats declarations and names or missing info-interface symbols. Runtime signals include successful `RDS_INFO_COUNTERS` queries, plausible nonzero send/receive counters under traffic, and inclusion of transport counters after the core counter block.
