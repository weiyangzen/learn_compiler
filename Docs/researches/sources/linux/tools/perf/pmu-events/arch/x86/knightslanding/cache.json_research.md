# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/cache.json

## Purpose

`cache.json` is the Knights Landing core PMU catalog for cache, retired memory uop, prefetch, and offcore response events. It lets perf expose named events for L2 references and misses, L2 queue rejects, instruction-cache fetch stalls, load/store retirement, precise load outcomes, and a large matrix of offcore request/response filters for code reads, data reads, RFOs, prefetches, bus locks, partial accesses, streaming stores, and uncacheable code reads.

## Important APIs and Data Structures

- The file is a JSON array with 213 event records.
- Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`.
- All normal programmable events in this file are constrained to counters `0,1`, matching the Knights Landing core unit capacity in `counter.json`.
- `OFFCORE_RESPONSE` entries use `EventCode` `0xB7`, `UMask` `0x1`, and, for filtered variants, `MSRIndex` `0x1a6,0x1a7` plus an `MSRValue` filter.
- Three retired-load events carry `PEBS` and `Data_LA`: `MEM_UOPS_RETIRED.HITM`, `MEM_UOPS_RETIRED.L2_HIT_LOADS`, and `MEM_UOPS_RETIRED.L2_MISS_LOADS`.
- Non-offcore event families include `CORE_REJECT_L2Q`, `FETCH_STALL`, `L2_PREFETCHER`, `L2_REQUESTS`, `L2_REQUESTS_REJECT`, and `MEM_UOPS_RETIRED`.

## Control Flow

This file has declarative control flow. Perf's PMU event tooling parses each object, validates the JSON schema, and turns the event names into generated tables. At runtime, a request such as `L2_REQUESTS.MISS` maps to the event select/umask pair in this file, while a request such as `OFFCORE_RESPONSE.ANY_DATA_RD.L2_HIT_NEAR_TILE` additionally programs the offcore response MSR filter before counting.

The event set is organized as a hierarchy. Simple L2 and retired-uop events provide direct counter encodings. The offcore portion expands request classes, such as `ANY_CODE_RD`, `ANY_DATA_RD`, `ANY_RFO`, `DEMAND_DATA_RD`, `PF_L1_DATA_RD`, and `PF_SOFTWARE`, across response classes such as `ANY_RESPONSE`, `OUTSTANDING`, `L2_HIT_THIS_TILE_*`, `L2_HIT_NEAR_TILE_*`, `L2_HIT_FAR_TILE_*`, and `L2_MISS`.

## Dependencies

The file depends on perf's x86 PMU JSON schema, Knights Landing core event encodings, offcore response MSR support, PEBS/Data Linear Address support for the marked retired-load events, and the two generic core counters declared in `counter.json`. The offcore filters depend on the architectural meaning of MSRs `0x1a6` and `0x1a7`; their `MSRValue` values are part of the event identity, not descriptive metadata.

## Integration Points

These names are consumed by `perf list`, `perf stat -e`, `perf record -e`, and any derived metric files that refer to Knights Landing cache or offcore behavior by `EventName`. The file complements `memory.json`: this file focuses on cache-line ownership, tile locality, offcore request classes, and L2 hit/miss outcomes, while `memory.json` focuses on DDR, MCDRAM, near/far memory, and non-DRAM target classifications.

## Risks

The largest risk is incorrect offcore MSR programming because most records are filtered `OFFCORE_RESPONSE` events and a wrong `MSRValue` changes the counted traffic while leaving the event syntactically valid. Some descriptions mention SNC4 or near/far tile assumptions, so results can be topology- or cluster-mode-dependent. PEBS/Data_LA events require hardware and kernel support for precise sampling; treating them as ordinary counters loses an important capability. The repeated event matrix also makes copy/paste errors in request class, response class, or sample period hard to detect by shape alone.

## Test and Build Signals

`jq empty` validates the file as JSON. Build-time confidence comes from successful perf PMU event table generation and from `perf list` showing representative names such as `L2_REQUESTS.MISS`, `MEM_UOPS_RETIRED.L2_MISS_LOADS`, and filtered `OFFCORE_RESPONSE.*` events. Runtime checks on Knights Landing hardware should include direct counting of simple events, at least one PEBS-capable retired-load sample, and at least one offcore response event that verifies `MSRIndex`/`MSRValue` filter programming.
