# Research: sources/linux/include/trace/events/damon.h

## Purpose
This header defines the `damon` trace system for Data Access MONitor activity. It records DAMOS scheme statistics, effective sizes, pre-apply region state, monitor interval tuning, and aggregated access results.

## Important APIs/Data Structures
Tracepoints are `damos_stat_after_apply_interval`, `damos_esz`, `damos_before_apply`, `damon_monitor_intervals_tune`, and `damon_aggregated`. They snapshot `struct damos_stat` counters and `struct damon_region` address/access/age fields.

## Control Flow
After a scheme interval, stats are copied into scalar fields. Effective size and interval tuning events record simple values. `damos_before_apply` is a `TRACE_EVENT_CONDITION` gated by `do_trace`, so region details are captured only when requested. Aggregation events record target id, region count, address range, accesses, and age.

## Dependencies
It includes `linux/damon.h`, `linux/types.h`, and `linux/tracepoint.h`.

## Integration Points
DAMON core and DAMOS code use `damon:*` events to expose monitoring results and scheme application decisions to tracing tools.

## Risks
Region tracing can be high-volume and reveal process memory layout. `damos_before_apply` converts basis-point access counts by dividing by 10000, while `damon_aggregated` records raw `nr_accesses`, so consumers must not conflate units.

## Test/Build Signals
Signals include generated conditional event metadata, visible stats after scheme intervals, region traces only when `do_trace` is true, and runtime aggregation output with expected ranges and access counts.
