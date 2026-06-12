# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/cache.json

## Purpose

This JSON file defines 275 Broadwell cache, memory, lock, TLB, and offcore response PMU events for perf. It covers L1D miss state, L2 request and transition accounting, retired memory uops, longest-latency cache references and misses, offcore request/outstanding state, a large `OFFCORE_RESPONSE` encoding matrix, cache-line sharing/snoop outcomes, and split lock detection.

## Important APIs/Data Structures

The file is a top-level JSON array of event records. Common fields include `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`. Additional hardware-specific fields include `AnyThread`, `PEBS`, `Errata`, `MSRIndex`, `MSRValue`, and `Data_LA`.

The dominant structures are event families. `L2_RQSTS.*` and `L2_TRANS.*` describe L2 cache accesses and transitions; `MEM_LOAD_UOPS_RETIRED.*` and `MEM_UOPS_RETIRED.*` describe retired memory operations and support PEBS sampling; `OFFCORE_REQUESTS*` describe outstanding offcore work; and `OFFCORE_RESPONSE.*` maps request and response filters onto `EventCode` values `0xB7, 0xBB` plus offcore response MSRs `0x1a6,0x1a7`.

## Control Flow

There is no executable control flow in this file. The operational flow is declarative: perf ingests the event records, exposes `EventName` values to users, and programs the PMU using the encoded event selectors, masks, counter constraints, and MSR filters.

Offcore response entries add an extra configuration step. When an `OFFCORE_RESPONSE.*` event with `MSRIndex` and `MSRValue` is selected, perf must program the corresponding offcore response MSR filter as well as the architectural event selector. PEBS-capable memory events can take a different sampling path from ordinary counting because the event metadata marks them as precise-event candidates.

## Dependencies

The file depends on Broadwell core PMU semantics for event selectors such as `0x24`, `0x48`, `0x79`, `0xB7`, and `0xBB`. It also depends on perf support for model-specific fields such as `MSRIndex`/`MSRValue`, `PEBS`, `Data_LA`, `AnyThread`, `CounterMask`, and counter restrictions.

It is a key dependency for Broadwell metrics in `bdw-metrics.json`. Memory-bound, L1/L2/L3, data-sharing, false-sharing, load-latency, bandwidth, split-load, split-store, store-latency, and lock-latency metrics all resolve to events defined here. The file also depends indirectly on `counter.json` because entries with `Counter` values such as `0,1,2,3` or `2` must be schedulable on the declared Broadwell core counters.

## Integration Points

Perf list/stat/record integrations use this file to expose user-facing event names such as `L1D.REPLACEMENT`, `L2_RQSTS.DEMAND_DATA_RD_MISS`, `MEM_LOAD_UOPS_RETIRED.L3_MISS`, and `OFFCORE_RESPONSE.DEMAND_DATA_RD.L3_HIT.SNOOP_HITM`. The event names also serve as formula symbols for Broadwell metrics.

The `OFFCORE_RESPONSE` matrix is the major integration point with uncore-like memory analysis from the core PMU. Entries combine request type, supplier or L3 hit state, and snoop outcome into concrete MSR filters. Retired memory uop entries with PEBS integrate with precise sampling workflows and data address collection, while lock and split events integrate with contention and memory-alignment analysis.

## Risks

The most significant risk is encoding drift in the offcore response matrix. Many entries share `EventCode` and `UMask` but differ only by long `MSRValue` bitmasks, so a copied or transposed value can silently measure the wrong request or snoop category.

Counter restrictions are another risk. Some events are restricted to a single counter, for example L1D pending events on counter `2`, and invalid scheduling can fail or force multiplexing. Errata markers such as `BDM100`, `BDE70`, `BDM35`, and `BDM76` indicate events with known hardware caveats, so consumers should not treat every count as equally reliable.

Semantics are narrow to Broadwell. Names such as `MEM_LOAD_UOPS_L3_HIT_RETIRED.XSNP_HITM` are easy to read as generic cache metrics, but their exact meaning, precision, and errata depend on this CPU model and the perf parser's handling of the metadata.

## Test/Build Signals

Basic validation is that the file parses as JSON and contains 275 event objects. Build validation should include successful generation of perf's PMU event tables and no duplicate or malformed event records from this file.

Runtime signals include `perf list` showing representative event families, `perf stat -e L1D.REPLACEMENT,L2_RQSTS.REFERENCES,LONGEST_LAT_CACHE.MISS` on Broadwell, successful use of at least one PEBS-capable retired memory event in sampling mode, and successful programming of an `OFFCORE_RESPONSE.*` event. Important failure signals are unsupported MSR filter programming, unresolved event symbols in `bdw-metrics.json`, counter scheduling conflicts, and warnings tied to documented errata.
