# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen1/cache.json

## Purpose
Defines 56 AMD Zen 1 cache events spanning instruction cache fetch/miss/fill behavior, instruction-side TLB misses, L2 request groups, L2 cache request status, hardware prefetch hits/misses, L3 request/miss/latency events, and data-cache refill sources.

## Important APIs/data structures
The top-level structure is a JSON array with 56 entries. 56 entries define raw PMU aliases with `EventName`; representative names include `ic_fw32`, `ic_fw32_miss`, `ic_cache_fill_l2`, `ic_cache_fill_sys`, `bp_l1_tlb_miss_l2_hit`, `bp_l1_tlb_miss_l2_miss`, `bp_snp_re_sync`, `ic_fetch_stall.ic_stall_any`. The file uses explicit PMU `Unit` values: `L3PMC`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `UMask`, `Unit`.

## Control flow
Perf reads the array as raw core and L3PMC aliases. EventCode and UMask values are programmed when aliases are selected; Unit=L3PMC entries target the L3 PMU.

## Dependencies
Depends on Zen 1 core PMU and L3PMC units. Many entries are building blocks for recommended L2/L3 cache metrics and share names referenced by MetricExpr strings.

## Integration points
Feeds low-level cache analysis and recommended cache metrics. It bridges core-side L1/L2 observations with L3PMC package/cache-slice events.

## Risks
Some events have overlapping group names or aggregate masks; L3PMC scope differs from core scope. Incorrectly summing per-core and L3 events can distort cache ratios.

## Test/build signals
Build signals include JSON parse and preservation of Unit=L3PMC. Runtime checks should cover representative l2_request_g1.*, l2_cache_req_stat.*, l2_pf_*, and l3_* aliases.
