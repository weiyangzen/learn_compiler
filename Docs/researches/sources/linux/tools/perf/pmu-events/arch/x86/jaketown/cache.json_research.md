# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/cache.json

## Purpose

This file defines JakeTown core PMU events for cache, memory-load, memory-store, L2, and offcore-response analysis. It lets perf expose symbolic event names for L1D replacement and pending misses, L2 request and line movement, retired memory uops, LLC hit/miss classifications, offcore request occupancy, and detailed offcore response filters.

## Important APIs/data structures

The file is a JSON array of 123 event descriptors. Common fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `BriefDescription`. Some entries add `PublicDescription`, `CounterMask`, `AnyThread`, `PEBS`, `MSRIndex`, and `MSRValue`.

Important families include `L1D`, `L1D_BLOCKS`, `L1D_PEND_MISS`, `L2_L1D_WB_RQSTS`, `L2_LINES_IN`, `L2_LINES_OUT`, `L2_RQSTS`, `L2_STORE_LOCK_RQSTS`, `L2_TRANS`, `LONGEST_LAT_CACHE`, `MEM_LOAD_UOPS_RETIRED`, `MEM_LOAD_UOPS_LLC_HIT_RETIRED`, `MEM_LOAD_UOPS_LLC_MISS_RETIRED`, `MEM_UOPS_RETIRED`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, and `OFFCORE_RESPONSE`.

The `OFFCORE_RESPONSE` entries are structurally special: they use event encodings plus `MSRIndex: "0x1a6,0x1a7"` and an `MSRValue` filter to program offcore response selection.

## Control flow

This file is declarative metadata. Perf consumes it to map event names to core PMU programming. For ordinary events, the control path is event select plus unit mask plus optional counter mask. For offcore response events, perf must also write the specified filter value to one of the offcore response MSRs listed in `MSRIndex`.

PEBS-marked memory events can be used in precise sampling modes when the hardware and perf invocation support it. `AnyThread` modifies counting scope for the one event that counts pending cycles from any hardware thread on the physical core.

## Dependencies

The metadata depends on JakeTown core PMU encodings, perf support for PEBS attributes, counter masks, any-thread scope, and offcore-response MSR programming. The offcore entries depend on MSRs `0x1a6` and `0x1a7`, and their correctness is tied to the bit layout of JakeTown offcore request and response filters.

## Integration points

The file integrates directly with perf event lookup, `perf list`, `perf stat`, and precise memory sampling workflows. It also feeds derived metrics in `jkt-metrics.json`, including memory bound, L3 bound, DRAM bound, memory bandwidth, and memory latency formulas that reference events such as `MEM_LOAD_UOPS_RETIRED.LLC_HIT`, `MEM_LOAD_UOPS_RETIRED.LLC_MISS`, `OFFCORE_REQUESTS_OUTSTANDING.*`, and `CYCLE_ACTIVITY.*` from related files.

## Risks

Offcore response entries are high risk because both `MSRIndex` and `MSRValue` must be correct; a wrong bit can silently count a different request or response class. Grouping several offcore response events can also run into limited offcore MSR resources.

Counter masks convert some events from raw occurrence counts into cycle-qualified counts, so they must not be compared directly with unmasked variants. PEBS availability is hardware- and privilege-sensitive. Some event families represent demand traffic, prefetch traffic, RFOs, or stores, so derived formulas must preserve request type distinctions.

## Test/build signals

The file should parse as 123 JSON entries. Build validation should accept optional fields such as `PEBS`, `AnyThread`, `MSRIndex`, and `MSRValue`. Runtime checks include `perf list` showing the JakeTown cache and offcore names, `perf stat` successfully scheduling ordinary L1/L2 events, and offcore events either programming successfully or reporting clear scheduling/resource conflicts when the offcore MSRs are exhausted.
