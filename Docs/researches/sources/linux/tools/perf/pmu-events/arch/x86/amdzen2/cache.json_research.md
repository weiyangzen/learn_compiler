# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen2/cache.json

## Purpose
Defines 60 AMD Zen 2 cache events for L2 request groups, L2 hardware prefetch behavior, L2 cache request status, instruction cache fills, software prefetches, L3PMC requests/misses/latency, and data-cache refill source classifications.

## Important APIs/data structures
The top-level structure is a JSON array with 60 entries. 60 entries define raw PMU aliases with `EventName`; representative names include `l2_request_g1.rd_blk_l`, `l2_request_g1.rd_blk_x`, `l2_request_g1.ls_rd_blk_c_s`, `l2_request_g1.cacheable_ic_read`, `l2_request_g1.change_to_x`, `l2_request_g1.prefetch_l2_cmd`, `l2_request_g1.l2_hw_pf`, `l2_request_g1.group2`. The file uses explicit PMU `Unit` values: `L3PMC`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `UMask`, `Unit`.

## Control flow
Perf consumes the array as raw aliases. Unit=L3PMC entries target the L3 PMU, while the rest program core PMU counters using EventCode and UMask.

## Dependencies
Depends on Zen 2 cache hierarchy PMU encodings and L3PMC support. recommended.json formulas reference many of these names for aggregate L2 and L3 metrics.

## Integration points
Acts as the raw cache-event source for Zen 2 direct perf use and curated recommended cache metrics.

## Risks
The file includes both request-source and result-status events; wrong numerator/denominator pairing can produce invalid hit/miss rates. L3PMC counters may have package/cache-slice scope rather than per-thread scope.

## Test/build signals
Build signals are JSON validity and Unit preservation. Runtime tests should check l2_request_g1.*, l2_cache_req_stat.*, l2_pf_*, l3_*, and refill-source aliases.
