# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-dp/cache.json

## Purpose

`cache.json` defines Westmere-EP DP core PMU events for cache hierarchy, memory-retired, offcore request/response, store-buffer, split-lock, and latency-threshold analysis. It is a large raw-event catalog used by perf to expose cache and offcore behavior on the Westmere-EP dual-processor model.

## Important APIs/Data Structures

The file contains 286 event descriptors. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `BriefDescription`. Optional fields add important hardware programming semantics:

- `MSRIndex` and `MSRValue`: present on 185 events, mostly `OFFCORE_RESPONSE.*`, to program offcore response filter MSRs `0x1a6,0x1a7`.
- `PEBS`: present on 23 retired memory-load/store and latency-threshold events, marking events suitable for precise sampling.
- `CounterMask`: present on 4 `OFFCORE_REQUESTS_OUTSTANDING.*_NOT_EMPTY` events to count cycles with outstanding requests.

Major event families include `L1D`, `L1I`, `L2_DATA_RQSTS`, `L2_LINES_IN`, `L2_LINES_OUT`, `L2_RQSTS`, `L2_TRANSACTIONS`, `L2_WRITE`, `LONGEST_LAT_CACHE`, `MEM_INST_RETIRED`, `MEM_LOAD_RETIRED`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, `OFFCORE_RESPONSE`, `SQ_MISC`, and `STORE_BLOCKS`.

## Control Flow

Perf loads each descriptor as a model-specific core event. Simple L1/L2/cache-lock events map directly to event code, umask, and allowed counters. Retired memory events can participate in PEBS sampling. Offcore response events require a two-part programming flow: the architectural event selector uses `EventCode` `0xB7, 0xBB` and `UMask` `0x1`, while the offcore response filter is written through `MSRIndex` with the event-specific `MSRValue`. The many `OFFCORE_RESPONSE.<request>.<response>` combinations form a matrix over request classes and response locations.

## Dependencies

The descriptors depend on Westmere-EP DP core PMU encodings and on kernel/perf support for offcore response MSR filters. Counter restrictions are model-specific: many early cache events use counters `0,1`, while others can use `0,1,2,3`. PEBS behavior depends on hardware precise-event support and perf's sampling pipeline.

## Integration Points

This file integrates with `perf list`, `perf stat`, PEBS-based sampling for memory-retired events, and offcore response analysis workflows. It complements the Westmere-EP DP `counter.json` descriptor, which states that the core PMU has 4 generic and 4 fixed counters, and other Westmere category files that define non-cache events.

## Risks

The largest risk is incorrect offcore MSR programming: many events share the same event selector and only differ by `MSRValue`, so a wrong filter value changes the measured request/response class while still producing counts. The file also contains many similarly named L2 MESI-state events, which can be confused when building metrics. PEBS-marked events should not be assumed precise if the running kernel or hardware mode does not allow precise sampling. Counter constraints can make event groups fail or multiplex unexpectedly.

## Test/Build Signals

Validation signals include JSON parsing success, generated event tables with 286 cache events, preservation of `MSRIndex`, `MSRValue`, `PEBS`, and `CounterMask` fields, and `perf list` exposing the Westmere-EP DP cache/offcore names. Runtime smoke tests should include a simple L1/L2 event, a PEBS-capable `MEM_LOAD_RETIRED.*` event, an `OFFCORE_REQUESTS_OUTSTANDING.*_NOT_EMPTY` event with counter mask, and an `OFFCORE_RESPONSE.*` event that requires offcore MSR programming.
