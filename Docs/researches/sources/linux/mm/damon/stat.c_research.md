# Research: sources/linux/mm/damon/stat.c

## Purpose
This file implements `damon_stat`, a simple DAMON-based statistics module that monitors system RAM and publishes estimated memory bandwidth plus memory idle-time percentiles through module parameters.

## Important APIs/Data Structures
- Read-only parameters: `estimated_memory_bandwidth`, `memory_idle_ms_percentiles[101]`, and `aggr_interval_us`.
- `damon_stat_build_ctx()` creates a physical-address DAMON context with auto-tuned intervals and a target covering system RAM.
- `damon_stat_set_estimated_memory_bandwidth()` computes bytes-per-second from region sizes and access counts.
- `damon_stat_set_idletime_percentiles()` sorts regions by signed idle time and fills 0-100 percentiles weighted by region size.
- `damon_stat_damon_call_fn()` refreshes the exported values at most every five seconds.

## Control Flow
The `enabled` module parameter starts or stops the statistic context. Start creates a new `damon_ctx`, selects `DAMON_OPS_PADDR`, configures monitoring attributes, walks system RAM resources to set the target range, starts DAMON, and installs a repeated callback. The callback records the current aggregation interval, estimates bandwidth, and updates percentiles. Stop halts DAMON and destroys the context.

## Dependencies
The file depends on DAMON core APIs, physical-address operations, `walk_system_ram_res()`, jiffies timing, sorting, module parameter infrastructure, and resource-to-core-address conversion through `addr_unit`.

## Integration Points
`damon_stat` integrates with the paddr DAMON backend and exports its results as module parameters rather than sysfs DAMON scheme directories. It also uses DAMON interval auto-tuning through `struct damon_intervals_goal`.

## Risks
The percentile calculation assumes at least one monitored region and divides by total monitored size. Allocation failure during sorting silently skips percentile refresh. Results are periodically refreshed rather than exact on read, and the five-second throttle can make short-lived changes invisible. If physical DAMON ops are unavailable or no system RAM resource is walked, start fails.

## Test/Build Signals
Build signals include successful module init and registered physical DAMON ops. Runtime signals are nonzero `aggr_interval_us`, changing bandwidth estimates, and populated percentile values while `enabled` is `Y`. DAMON core KUnit tests cover region access accounting and attribute validation used by this module.
