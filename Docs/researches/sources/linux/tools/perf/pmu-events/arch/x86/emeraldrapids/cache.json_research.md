# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/cache.json

## Purpose

This JSON file defines Emerald Rapids cache and memory-access PMU events for Linux perf. It covers core snoop responses, L1D and L2 behavior, LLC references, retired memory instructions, precise load hit/miss levels, offcore request classes, outstanding offcore requests, software prefetches, split accesses, remote and local DRAM outcomes, and snoop-forward or HITM responses.

The file contains 125 event records and reflects a server-class x86 PMU with richer cache-coherency and offcore topology than the Elkhart Lake files.

## Important APIs/Data Structures

The top-level data structure is a JSON array of event objects. Fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, `CounterMask`, `EdgeDetect`, `Data_LA`, `MSRIndex`, `MSRValue`, and `Deprecated`.

Important families include `CORE_SNOOP_RESPONSE.*`, `L1D.*`, `L1D_PEND_MISS.*`, `L2_LINES_*`, `L2_REQUEST.*`, `L2_RQSTS.*`, `L2_TRANS.*`, `LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.*`, `MEM_LOAD_*`, `MEM_STORE_RETIRED.*`, `OCR.*`, `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `SQ_MISC.BUS_LOCK`, and `SW_PREFETCH_ACCESS.*`.

## Control Flow

At build time, perf's pmu-events tooling parses this file and emits Emerald Rapids model event tables. Runtime event lookup maps symbolic names to PMU encodings. Basic cache events program event code and umask directly, while offcore/OCR events may require `MSRIndex` and `MSRValue` programming. Events with `CounterMask` or `EdgeDetect` add extra hardware filter attributes.

There is no procedural control flow within the file. The control behavior is determined by optional fields on each event record and by perf's x86 PMU programming path.

## Dependencies

This file depends on Emerald Rapids PMU hardware semantics for server cache hierarchy, snoop responses, offcore request filtering, and precise memory events. It also depends on perf's JSON schema and support for optional fields such as `CounterMask`, `EdgeDetect`, `Data_LA`, `MSRIndex`, and `MSRValue`.

It should be considered alongside `emeraldrapids/counter.json`, which declares eight generic and four fixed core counters plus many uncore units. Although this cache file is core-event focused, its event semantics involve server uncore topology, remote memory, and coherency fabric behavior.

## Integration Points

The generated records integrate with `perf list`, `perf stat`, `perf record`, memory-latency analysis, cache-coherency diagnosis, and offcore request analysis on Emerald Rapids systems. `MEM_LOAD_L3_HIT_RETIRED.*` and `MEM_LOAD_L3_MISS_RETIRED.*` events integrate with locality, remote DRAM, remote HITM, and snoop-forward investigations.

`OFFCORE_REQUESTS_OUTSTANDING.*` records integrate with occupancy-style analysis, while `OCR.*` records provide response filtering for reads, RFOs, prefetches, modified writes, and streaming writes.

## Risks

Server offcore and snoop events are highly semantic. Wrong `MSRValue`, `CounterMask`, or event naming can produce plausible but incorrect data. Remote cache, SNC cache, HITM, and forwarded-data distinctions require platform context, so users can misread topology-specific events as generic cache misses.

Some records are aliases or closely related variants, for example L2 request families and memory load retired families. Scripts should use stable symbolic names but still account for deprecation markers and model-specific availability.

## Test/Build Signals

Source validation includes successful JSON parsing as a 125-record array and schema coverage for optional offcore and counter-mask fields. Build validation is successful perf pmu-events generation for Emerald Rapids. Runtime smoke tests include `perf stat -e L2_RQSTS.REFERENCES,LONGEST_LAT_CACHE.MISS,MEM_LOAD_RETIRED.L3_MISS` and an offcore check such as `perf stat -e OFFCORE_REQUESTS.DEMAND_DATA_RD` on matching hardware.
