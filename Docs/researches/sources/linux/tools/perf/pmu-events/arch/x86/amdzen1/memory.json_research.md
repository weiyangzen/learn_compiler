# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen1/memory.json

## Purpose
Defines 31 AMD Zen 1 memory and load/store events, including locks, load/store dispatch classes, store-to-load forwarding, data-cache accesses, MAB allocations, DC misses, TLB misses, DC refills by local/remote source, and TLB flushes.

## Important APIs/data structures
The top-level structure is a JSON array with 31 entries. 31 entries define raw PMU aliases with `EventName`; representative names include `ls_locks.bus_lock`, `ls_dispatch.ld_st_dispatch`, `ls_dispatch.store_dispatch`, `ls_dispatch.ld_dispatch`, `ls_stlf`, `ls_dc_accesses`, `ls_mab_alloc.dc_prefetcher`, `ls_mab_alloc.stores`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `UMask`.

## Control flow
Perf imports the aliases and programs core PMU counters with EventCode and UMask when requested. The events distinguish dispatch, cache access/miss, refill source, and translation activity.

## Dependencies
Depends on Zen 1 load/store PMU encodings. Recommended cache and TLB metrics use related aliases such as all_dc_accesses and refill/TLB counters.

## Integration points
Pairs with cache.json to describe memory hierarchy behavior from load/store execution through cache refill source and TLB behavior.

## Risks
Some events are dispatch counts, some are accesses, some are misses, and some are refill-source classifications. Ratios must align numerator and denominator semantics.

## Test/build signals
Build checks are JSON parse and alias emission. Runtime smoke tests should exercise ls_dispatch.*, ls_dc_accesses, ls_dc_miss, ls_l1_d_tlb_miss.*, and refill-source events.
