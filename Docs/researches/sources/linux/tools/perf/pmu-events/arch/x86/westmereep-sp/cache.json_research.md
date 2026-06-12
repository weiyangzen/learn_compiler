# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-sp/cache.json

## Purpose

This file defines 325 Westmere-EP SP cache, memory-retirement, offcore-request, offcore-response, and store-queue PMU events. It is the largest listed table and provides detailed cache hierarchy and offcore response coverage for the SP variant.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Fields include the standard `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`, plus optional `CounterMask`, `MSRIndex`, `MSRValue`, and `PEBS`. Large event families include `OFFCORE_RESPONSE` with 203 entries, `MEM_INST_RETIRED` with thresholded latency events, `L2_RQSTS`, `L2_DATA_RQSTS`, `L2_WRITE`, `OFFCORE_REQUESTS`, and `OFFCORE_REQUESTS_OUTSTANDING`.

## Control Flow

There is no executable control flow. Consumers load the event objects and, for offcore-response and latency-threshold events, also honor MSR programming fields. Counter-mask variants such as `OFFCORE_REQUESTS_OUTSTANDING.*_NOT_EMPTY` count cycles with outstanding requests rather than raw request totals.

## Dependencies

The file depends on Westmere-EP SP PMU encodings for L1/L2/LLC, retired memory operations, PEBS load events, and offcore response filter MSRs. Many offcore response events use `MSRIndex` and `MSRValue`; many retired memory and latency-above-threshold entries are PEBS-capable.

## Integration Points

Perf uses this category for cache hierarchy, offcore traffic, memory latency, and store-block analysis on the SP model. It complements `memory.json`, which carries a smaller SP offcore DRAM/LLC miss subset, and the virtual-memory file, which focuses on translation.

## Risks

The primary risk is losing optional fields during table generation: missing `MSRValue` changes offcore filtering, missing `PEBS` changes precise sampling expectations, and missing `CounterMask` changes cycle/count semantics. Similar names such as `LOCAL_CACHE`, `LOCAL_CACHE_DRAM`, `REMOTE_CACHE`, and `REMOTE_CACHE_DRAM` must remain distinct.

## Test/Build Signals

Validation should confirm 325 entries, 203 `OFFCORE_RESPONSE.*` entries, and preservation of MSR-backed threshold and offcore entries. Generated perf tables should expose representative names such as `L2_RQSTS.MISS`, `MEM_INST_RETIRED.LATENCY_ABOVE_THRESHOLD_128`, and `OFFCORE_RESPONSE.ANY_DATA.LOCAL_CACHE_DRAM`.
