# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/cache.json

## Purpose

This JSON file defines Snow Ridge core PMU events for cache, memory-access, and offcore-response behavior. It covers L1 dirty evictions, L2 requests and rejects, LLC references and misses, memory-bound stall attribution, retired memory uops, load-hit levels, and many offcore response (`OCR.*`) filters.

The file contains 120 records and serves as the main Snow Ridge cache and memory-access event catalog.

## Important APIs/Data Structures

The file is a JSON array of event objects using fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Some memory-load events include `PEBS: "1"` and `Data_LA: "1"`, indicating precise sampling and data linear address support. Some offcore-response events use `MSRIndex` and `MSRValue`, and at least one event includes `Deprecated`.

The top-level event families are `L2_REQUEST.*`, `L2_REJECT_XQ.ANY`, `CORE_REJECT_L2Q.ANY`, `LONGEST_LAT_CACHE.*`, `MEM_BOUND_STALLS.*`, `MEM_LOAD_UOPS_RETIRED.*`, `MEM_UOPS_RETIRED.*`, and `OCR.*`. The `OCR` group is the largest, with 87 records that filter request type, response class, L3 hit state, snoop outcome, outstanding cycles, and writeback or streaming-write behavior.

All ordinary core events target counters `0,1,2,3`. `SampleAfterValue` is commonly `200003`, while precise load events use PEBS-capable records for memory hierarchy attribution.

## Control Flow

The file itself is declarative. Perf generation converts each record into event metadata. Runtime selection maps a name such as `L2_REQUEST.MISS`, `MEM_LOAD_UOPS_RETIRED.L3_HIT`, or `OCR.DEMAND_DATA_RD.L3_HIT.SNOOP_HITM` to the raw event code, umask, and, for offcore events, the required MSR filter value.

Typical diagnostic flow starts with aggregate cache pressure (`LONGEST_LAT_CACHE.REFERENCE` and `.MISS`), then narrows to L2 hit/miss/reject behavior, memory-bound stall classes, precise load-retirement hit levels, and finally `OCR.*` response filters for detailed source and snoop attribution.

## Dependencies

The records depend on Snow Ridge core PMU encodings and offcore response MSR filtering semantics. PEBS and data-linear-address support depend on hardware capabilities and perf's precise event handling.

The file also depends on perf's shared JSON schema for event fields and on the core counter inventory from the same architecture family. Offcore-response records depend on correct programming of both the event selector and the associated offcore response MSR filter.

## Integration Points

The cache events integrate with `perf list`, `perf stat`, and `perf record` workflows for memory hierarchy analysis. `MEM_LOAD_UOPS_RETIRED.*` PEBS events are integration points for sampled data-source analysis. `OCR.*` entries integrate with lower-level offcore response machinery and are useful for NUMA, coherence, snoop, and L3-hit investigations.

`MEM_BOUND_STALLS.IFETCH*` also ties this cache catalog to frontend and virtual-memory analysis because instruction-cache or ITLB misses can manifest as memory-bound fetch stalls. `TOPDOWN_FE_BOUND.ICACHE` provides a topdown-style bridge from high-level frontend-bound analysis to instruction-cache causes.

## Risks

Offcore response events are easy to misconfigure if `MSRIndex` or `MSRValue` handling is lost during generation. They also have overlapping filters, so naive summation across `OCR.*` records can double count or mix response dimensions.

Some events count stalls or outstanding conditions rather than completed requests. `MEM_BOUND_STALLS.*`, `OCR.*.OUTSTANDING`, and request-count events should not be combined as if they share the same unit. PEBS-specific fields require precise sampling support; on unsupported hardware or with constrained counters, availability may differ from the JSON declaration.

## Test/Build Signals

The file parsed as a JSON array with 120 records. Category counts include `L2_REQUEST=4`, `LONGEST_LAT_CACHE=2`, `MEM_BOUND_STALLS=9`, `MEM_LOAD_UOPS_RETIRED=7`, `MEM_UOPS_RETIRED=7`, `OCR=87`, plus single records for `CORE_REJECT_L2Q`, `DL1`, `L2_REJECT_XQ`, and `TOPDOWN_FE_BOUND`.

Validation should include pmu-events generation, `perf list` visibility for representative names, and targeted runtime checks for both ordinary events (`L2_REQUEST.MISS`, `LONGEST_LAT_CACHE.MISS`) and MSR-filtered events (`OCR.DEMAND_DATA_RD.ANY_RESPONSE`, `OCR.DEMAND_RFO.OUTSTANDING`) on Snow Ridge hardware.
