# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/virtual-memory.json

## Purpose
Defines nine Alder Lake-N virtual-memory events for DTLB load/store completed walks, ITLB walk and PDE-cache misses, load-head DTLB miss classification, and retired memory uops with DTLB misses.

## Important APIs/data structures
The top-level structure is a JSON array with 9 entries. 9 entries define raw PMU aliases with `EventName`; representative names include `DTLB_LOAD_MISSES.WALK_COMPLETED`, `DTLB_STORE_MISSES.WALK_COMPLETED`, `ITLB_MISSES.MISS_CAUSED_WALK`, `ITLB_MISSES.PDE_CACHE_MISS`, `ITLB_MISSES.WALK_COMPLETED`, `LD_HEAD.DTLB_MISS_AT_RET`, `MEM_UOPS_RETIRED.DTLB_MISS`, `MEM_UOPS_RETIRED.DTLB_MISS_LOADS`. Observed fields are `BriefDescription`, `Counter`, `Data_LA`, `Deprecated`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, `UMask`.

## Control flow
Perf consumes each JSON object as a raw alias. At runtime, aliases resolve to core PMU encodings and allow direct counting of translation-related behavior.

## Dependencies
Depends on DTLB_LOAD_MISSES, DTLB_STORE_MISSES, ITLB_MISSES, LD_HEAD, and MEM_UOPS_RETIRED PMU events. It is smaller than the hybrid alderlake table and lacks per-Unit core/atom duplication.

## Integration points
Used with memory.json and cache.json to distinguish translation misses from cache misses and memory-response latency.

## Risks
The file captures broad completed walks rather than every page-size-specific breakdown. Users comparing with Alder Lake hybrid events need to account for the reduced event set.

## Test/build signals
Build signals are JSON parse and alias generation. Runtime smoke tests should request DTLB_LOAD_MISSES.WALK_COMPLETED, ITLB_MISSES.WALK_COMPLETED, and MEM_UOPS_RETIRED.DTLB_MISS*.
