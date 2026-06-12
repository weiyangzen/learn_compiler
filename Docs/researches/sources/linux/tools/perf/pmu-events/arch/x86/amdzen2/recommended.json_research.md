# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen2/recommended.json

## Purpose
Defines 28 AMD Zen 2 recommended aliases and derived metrics for branch prediction, L2 cache access/hit/miss aggregation, L3 read miss latency, instruction-fetch miss ratio, data-cache miss ratio, data fabric, and TLB miss ratios.

## Important APIs/data structures
The top-level structure is a JSON array with 28 entries. 17 entries define raw PMU aliases with `EventName`; representative names include `all_dc_accesses`, `l2_cache_accesses_from_ic_misses`, `l2_cache_accesses_from_dc_misses`, `l2_cache_misses_from_ic_miss`, `l2_cache_misses_from_dc_misses`, `l2_cache_hits_from_ic_misses`, `l2_cache_hits_from_dc_misses`, `l2_cache_hits_from_l2_hwpf`. 11 entries define derived metrics with `MetricName` and `MetricExpr`; representative names include `branch_misprediction_ratio`, `all_l2_cache_accesses`, `l2_cache_accesses_from_l2_hwpf`, `all_l2_cache_misses`, `l2_cache_misses_from_l2_hwpf`, `all_l2_cache_hits`, `l3_read_miss_latency`, `ic_fetch_miss_ratio`. The file uses explicit PMU `Unit` values: `L3PMC`. Metric grouping tokens present here include `branch_prediction`, `data_fabric`, `l2_cache`, `l3_cache`, `tlb`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `MetricConstraint`, `MetricExpr`, `MetricGroup`, `MetricName`, `PerPkg`, `ScaleUnit`, `UMask`, `Unit`.

## Control flow
Perf handles mixed object types: EventName entries become aliases, while MetricName entries are formulas evaluated from lower-level event aliases using MetricExpr and d_ratio helpers.

## Dependencies
Depends on Zen 2 branch, cache, core, data-fabric, and memory event names. Metric groups include branch_prediction, l2_cache, l3_cache, data_fabric, and tlb.

## Integration points
This is the curated high-level metric layer for Zen 2, letting users request recommended metric groups without manually composing raw event formulas.

## Risks
Formula dependencies must stay in sync with raw alias names. L3 latency and cache ratios may combine counters with different scopes, so hardware topology and aggregation settings matter.

## Test/build signals
Build signals are JSON parsing and MetricExpr compilation. Runtime validation should use perf stat -M branch_misprediction_ratio, all_l2_cache_accesses, all_l2_cache_misses, l3_read_miss_latency, and TLB ratios on Zen 2 hardware.
