# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen1/recommended.json

## Purpose
Defines 28 AMD Zen 1 recommended events and metrics. It combines direct aliases and 11 MetricExpr formulas for branch prediction, L2 cache accesses/hits/misses, L3 read miss latency, instruction fetch miss ratio, data-cache miss ratio, and TLB miss ratios.

## Important APIs/data structures
The top-level structure is a JSON array with 28 entries. 17 entries define raw PMU aliases with `EventName`; representative names include `all_dc_accesses`, `l2_cache_accesses_from_ic_misses`, `l2_cache_accesses_from_dc_misses`, `l2_cache_misses_from_ic_miss`, `l2_cache_misses_from_dc_misses`, `l2_cache_hits_from_ic_misses`, `l2_cache_hits_from_dc_misses`, `l2_cache_hits_from_l2_hwpf`. 11 entries define derived metrics with `MetricName` and `MetricExpr`; representative names include `branch_misprediction_ratio`, `all_l2_cache_accesses`, `l2_cache_accesses_from_l2_hwpf`, `all_l2_cache_misses`, `l2_cache_misses_from_l2_hwpf`, `all_l2_cache_hits`, `l3_read_miss_latency`, `ic_fetch_miss_ratio`. The file uses explicit PMU `Unit` values: `L3PMC`. Metric grouping tokens present here include `branch_prediction`, `data_fabric`, `l2_cache`, `l3_cache`, `tlb`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `MetricConstraint`, `MetricExpr`, `MetricGroup`, `MetricName`, `PerPkg`, `ScaleUnit`, `UMask`, `Unit`.

## Control flow
Perf treats entries with EventName as aliases and entries with MetricName as derived metrics. MetricExpr values compose lower-level event aliases using arithmetic and d_ratio helpers.

## Dependencies
Depends on event aliases from Zen 1 branch, cache, core, data-fabric, and memory files. Metric groups include branch_prediction, l2_cache, l3_cache, data_fabric, and tlb.

## Integration points
This is the curated user-facing Zen 1 metric layer for perf list and perf stat -M, turning raw counters into recommended ratios and aggregate cache measures.

## Risks
Metric formulas depend on exact lower-level alias names and valid denominators. Mixed raw events and metrics in one file require consumers to handle both schemas.

## Test/build signals
Build signals are JSON parsing plus metric expression compilation. Runtime checks should run perf stat -M branch_misprediction_ratio, all_l2_cache_accesses, l3_read_miss_latency, and TLB ratios on Zen 1 hardware.
