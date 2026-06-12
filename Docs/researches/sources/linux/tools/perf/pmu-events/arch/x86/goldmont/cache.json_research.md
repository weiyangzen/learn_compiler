# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmont/cache.json

## Purpose

`cache.json` defines 103 Goldmont core PMU aliases for cache, memory uop, and offcore response behavior. It covers L2 queue rejection, dirty L1 eviction, instruction-cache fill stalls, longest-latency cache references/misses, retired memory uops, load-hit source classifications, and a large set of `OFFCORE_RESPONSE` aliases for request and response-source combinations.

## Important APIs/data structures

The file is a JSON array of perf event objects. Observed fields are `BriefDescription`, `PublicDescription`, `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `PEBS`, `MSRIndex`, `MSRValue`, and `Data_LA`.

Important event families are:

- `MEM_LOAD_UOPS_RETIRED.*` for load hit/miss sources such as L1, L2, DRAM, WCB, and HITM.
- `MEM_UOPS_RETIRED.*` for retired load/store, split, and locked memory uops.
- `LONGEST_LAT_CACHE.*` for LLC-style references and misses.
- `CORE_REJECT_L2Q.ALL`, `L2_REJECT_XQ.ALL`, `DL1.DIRTY_EVICTION`, and `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES` for cache pipeline pressure.
- `OFFCORE_RESPONSE.*`, which dominates the file, with 83 aliases. These use offcore request/response filters such as demand data reads, RFOs, code reads, prefetches, streaming stores, L2 hits, L2 misses, HITM from another core, and snoop-miss/no-snoop outcomes.

Most offcore aliases include `MSRIndex` and `MSRValue`, which program the offcore response filter MSR in addition to the raw event selector.

## Control flow

The file has no executable control flow. Perf's generator reads each object and creates aliases. At runtime, selecting a non-offcore alias programs `EventCode` and `UMask` directly on a core counter. Selecting an `OFFCORE_RESPONSE.*` alias also programs the indicated offcore response MSR filter so that the raw event counts only the requested request/response class.

## Dependencies

The table depends on perf's PMU event schema, Goldmont model matching, and Goldmont core PMU encodings. The offcore aliases depend on kernel/perf support for programming offcore response MSRs and on the hardware-defined request/response filter bits represented by `MSRValue`.

## Integration points

The aliases are used by perf users and metrics that need cache-hit source, L2 miss, snoop, HITM, memory-uop, or offcore behavior. They integrate with Goldmont `memory.json` and `virtual-memory.json` by separating cache hierarchy and offcore response information from page-split, ordering, and TLB behavior.

## Risks

Offcore events are filter-heavy and easy to misconfigure if `MSRIndex` or `MSRValue` is wrong. Several aliases distinguish L2 misses by snoop or peer-core response, so aggregation must avoid double-counting overlapping request classes. Events with `PEBS` or load-latency attribution fields may require hardware and perf support beyond simple counting. Some events count cycles or queue conditions rather than discrete cache misses, so rates need careful normalization.

## Test/build signals

Structural validation should parse the JSON and confirm 103 event objects, including 83 `OFFCORE_RESPONSE` aliases and 82 entries with `MSRIndex`. Build validation is perf event-table generation. Runtime validation should check `perf list` visibility for `MEM_LOAD_UOPS_RETIRED.*`, `MEM_UOPS_RETIRED.*`, `LONGEST_LAT_CACHE.*`, and representative `OFFCORE_RESPONSE.*` aliases on Goldmont hardware, including grouped tests that exercise offcore MSR scheduling constraints.
