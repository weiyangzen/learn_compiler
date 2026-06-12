# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/cache.json

## Purpose

`cache.json` defines Rocket Lake PMU events for cache hierarchy, memory-source, offcore, prefetch, fill-buffer, and store-queue analysis. It is part of Linux `perf`'s x86 PMU event database for exposing Rocket Lake hardware events by stable symbolic names.

The file focuses on L1D and L2 behavior, retired memory load/store source information, L3 hit and snoop-response classification, offcore request pressure, software prefetches, and queue or bus-lock signals.

## Important APIs/Data Structures

The file is a JSON array of 109 event descriptor objects. Important fields include `EventName`, `BriefDescription`, optional `PublicDescription`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `MSRIndex`, `MSRValue`, `Data_LA`, and `SampleAfterValue`.

Major event families are:

- `L1D` and `L1D_PEND_MISS`: L1 data cache replacement, pending misses, fill-buffer full conditions, and L2 resource stalls.
- `L2_LINES_IN`, `L2_LINES_OUT`, `L2_RQSTS`, and `L2_TRANS`: L2 fills, evictions, request types, hits, misses, references, and writebacks.
- `MEM_INST_RETIRED`, `MEM_LOAD_RETIRED`, `MEM_LOAD_L3_HIT_RETIRED`, and `MEM_LOAD_MISC_RETIRED`: precise retired memory instructions and load-source classifications.
- `OCR.*`: offcore response events for demand code reads, demand data reads, RFOs, hardware prefetches, miscellaneous traffic, and streaming writes.
- `OFFCORE_REQUESTS` and `OFFCORE_REQUESTS_OUTSTANDING`: offcore request counts and outstanding-request cycle/occupancy events.
- `SQ_MISC` and `SW_PREFETCH_ACCESS`: store-queue and software prefetch instruction events.

The `OCR.*` records use `MSRIndex: 0x1a6,0x1a7` with event-specific `MSRValue` filters. The precise retired memory events set `Data_LA: 1`, indicating data linear address support for sampling.

## Control Flow

The file has no executable control flow. Perf consumes it as metadata:

1. PMU event generation reads Rocket Lake `cache.json`.
2. A user or metric selects a cache-related `EventName`.
3. Perf resolves the event to raw event code, unit mask, counter constraints, and any extra offcore-response MSR filter or data-address sampling capability.
4. The kernel PMU driver schedules the event and collects counts or samples.
5. Higher-level metrics combine these raw events into cache hit/miss, L2, L3, offcore, prefetch, and memory-source diagnostics.

Offcore response events add an extra programming step because event code `0xB7, 0xBB` is qualified by the offcore response MSR value.

## Dependencies

This file depends on the perf PMU JSON schema, Rocket Lake PMU event encodings, kernel support for precise memory events with data linear addresses, and x86 offcore-response MSR programming. It also depends on perf understanding `CounterMask` and `EdgeDetect` for threshold and phase-count events such as `L1D_PEND_MISS.FB_FULL_PERIODS`.

The event families depend on hardware definitions of L1D fill buffers, L2 request masks, offcore response filters, L3 snoop states, and retired load data-source attribution.

## Integration Points

The file integrates with `perf list`, `perf stat`, `perf record`, generated PMU event tables, and Rocket Lake metric formulas. It is a primary source for cache hit/miss metrics, memory-source sampling, offcore traffic analysis, prefetch effectiveness, store-queue pressure, and bus-lock detection.

`Data_LA` events integrate with precise sampling workflows that need the linear address of retired memory operations. `OCR.*` events integrate with offcore-response filtering and complement `memory.json`, which covers DRAM and L3-miss offcore responses.

## Risks

Offcore response filters are the largest risk. A wrong `MSRValue` can count the wrong request or snoop response while still producing syntactically valid perf events.

Precise load and retired memory events require correct `Data_LA` metadata and compatible hardware sampling support. Incorrect metadata can break address-based profiling or hide that an event is suitable for data-source analysis.

Aggregated L2 masks such as all references, all misses, and demand-only subsets must remain consistent with their component masks. Misclassification can corrupt cache ratio metrics. Counter capacity is also limited because many events only list counters `0,1,2,3`.

## Test/Build Signals

Useful signals include JSON syntax validation, successful perf PMU event table generation, and `perf list` showing representative `L2_RQSTS.*`, `MEM_LOAD_RETIRED.*`, `OCR.*`, `OFFCORE_REQUESTS.*`, and `SW_PREFETCH_ACCESS.*` names. Runtime smoke tests on Rocket Lake should exercise L1/L2 hits and misses, offcore/L3 hit responses, precise load sampling with data addresses, and offcore MSR-filtered events.
