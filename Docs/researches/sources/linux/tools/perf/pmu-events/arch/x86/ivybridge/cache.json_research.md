# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/cache.json

## Purpose
This JSON file defines 104 Ivy Bridge core PMU events related to cache hierarchy, memory uops, offcore requests, offcore responses, locks, split locks, and outstanding request pressure. It is the primary Ivy Bridge event table for L1D, L2, LLC, and offcore cache-observability names.

## Important APIs/data structures
The file is a JSON array of event objects. Key fields include `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `AnyThread`, `PEBS`, `MSRIndex`, `MSRValue`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Major families include `L1D`, `L1D_PEND_MISS`, `L2_RQSTS`, `L2_TRANS`, `LONGEST_LAT_CACHE`, `MEM_LOAD_UOPS_RETIRED`, `MEM_UOPS_RETIRED`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, `OFFCORE_RESPONSE`, and `SQ_MISC`.

## Control flow
The file is declarative. Perf parses the array, builds a name-to-encoding table, and uses optional fields to apply qualifiers such as any-thread counting, counter masks, PEBS capability, or offcore MSR filters. For `OFFCORE_RESPONSE.*` events, `MSRIndex` and `MSRValue` are part of the programming contract because the event select alone is not enough to define the response filter.

## Dependencies
The definitions depend on Ivy Bridge core PMU encodings and offcore-response MSR semantics. PEBS-marked memory-load events depend on precise-event support from the PMU and perf's sampling path. Events with constrained `Counter` values, such as some `L1D_PEND_MISS` variants limited to counter `2`, depend on perf scheduling respecting those restrictions.

## Integration points
The file integrates with generated perf event tables, `perf list`, `perf stat`, and `perf record` for cache and memory analysis on Ivy Bridge. It is also a dependency for Ivy Bridge metrics that refer to names such as `MEM_LOAD_UOPS_RETIRED.LLC_MISS`, `OFFCORE_REQUESTS_OUTSTANDING.DEMAND_DATA_RD`, and `L2_RQSTS.*`.

## Risks
Offcore events are high-risk because a wrong `MSRValue` changes the filtered transaction class while preserving a plausible event name. Counter constraints can cause scheduling failures when users group too many events. PEBS and non-PEBS events have different sampling behavior, and cache-hit or cache-miss names often refer to specific request types rather than all cache traffic.

## Test/build signals
Build signals include successful JSON parsing and event generation. Runtime validation should include `perf list` exposing Ivy Bridge cache events, `perf stat` accepting representative L2 and memory-uop events, and offcore events programming successfully on Ivy Bridge hardware. Useful smoke choices are `L1D.REPLACEMENT`, `L2_RQSTS.DEMAND_DATA_RD_HIT`, `MEM_LOAD_UOPS_RETIRED.LLC_MISS`, and one `OFFCORE_RESPONSE.*` event.
