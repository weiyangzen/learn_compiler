# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen2/memory.json

## Purpose
Defines 58 AMD Zen 2 load/store and memory events. Coverage includes bad status, speculative and non-speculative locks, retired flush/CPUID operations, load/store dispatch, store-to-load forwarding, DC access/miss behavior, MAB allocations, TLB misses, refill sources for demand/software/hardware prefetches, cycles not halted, and TLB flushes.

## Important APIs/data structures
The top-level structure is a JSON array with 58 entries. 58 entries define raw PMU aliases with `EventName`; representative names include `ls_bad_status2.stli_other`, `ls_locks.spec_lock_hi_spec`, `ls_locks.spec_lock_lo_spec`, `ls_locks.non_spec_lock`, `ls_locks.bus_lock`, `ls_ret_cl_flush`, `ls_ret_cpuid`, `ls_dispatch.ld_st_dispatch`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`, `UMask`.

## Control flow
Perf loads the aliases as core PMU events. Runtime selection programs the encoded counters and lets users distinguish dispatch, miss, refill-source, lock, and translation behaviors.

## Dependencies
Depends on Zen 2 load/store PMU encodings. Recommended cache/TLB metrics rely on related aliases from this file and cache.json.

## Integration points
Provides detailed memory-execution visibility for Zen 2 and complements cache.json by showing where loads, stores, and prefetch fills came from.

## Risks
The breadth of this file makes semantic mismatches likely: speculative lock events, retired serializing operations, refill-source classifications, and dispatch counters should not be mixed casually. Local versus remote refill source bits need topology awareness.

## Test/build signals
Build signals are JSON validity and generated aliases. Runtime smoke tests should cover locks, ls_dispatch.*, ls_dc_accesses/miss, TLB miss events, and ls_*_dc_fill source aliases.
