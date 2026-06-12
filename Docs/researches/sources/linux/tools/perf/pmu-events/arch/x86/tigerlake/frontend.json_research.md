# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/frontend.json

## Purpose

This JSON file defines Tiger Lake frontend PMU events for perf. It covers branch-resteer clears, decode stalls, DSB-to-MITE switches, instruction-cache events, instruction-delivery queue behavior, and frontend-retired latency/miss attribution.

## Important APIs and Data Structures

The file is an array of 39 event records. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, `MSRValue`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Event families include `BACLEARS`, `DECODE`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED`, `ICACHE_16B`, `ICACHE_64B`, `ICACHE_DATA`, `ICACHE_TAG`, `IDQ`, and `IDQ_UOPS_NOT_DELIVERED`.

## Control Flow

Perf treats each entry as a named selector for the core PMU. Some frontend events require threshold logic through counter masks, edge detection, or inversion. `FRONTEND_RETIRED.*` events use a shared event selector plus MSR filters to distinguish DSB misses, L1I misses, ITLB misses, L2 misses, and latency thresholds. IDQ events count delivered or undelivered uops to quantify fetch/decode bandwidth.

## Dependencies

The definitions depend on Tiger Lake frontend PMU semantics and perf support for counter masks, edge detection, inversion, and frontend-retired MSR filters. They also depend on core counter capacity from `counter.json`.

## Integration Points

These events feed perf investigations of frontend-bound workloads, instruction-cache misses, instruction TLB misses, decoder bottlenecks, DSB versus MITE delivery, and branch resteers. They connect directly to top-down metric groups such as `Frontend`, `FetchBW`, `FetchLat`, `DSB`, `DSBmiss`, `IcMiss`, and `tma_frontend_bound_group`.

## Risks

Many frontend records share selectors and differ only by masks or MSR filter values, making copy or parser mistakes high impact. Threshold events can be misread as raw event counts when they actually count cycles or occurrences above a threshold. Frontend-retired sampling can be sensitive to PEBS/MSR-filter support and may not align one-to-one with instruction-cache event counts.

## Test/Build Signals

Build validation should confirm MSR fields, counter masks, inversion, and edge-detect attributes survive table generation. Runtime signals include `perf list` exposing frontend families, instruction-cache stress increasing `ICACHE_*` and `FRONTEND_RETIRED.L1I_MISS`, branch-stress workloads increasing `BACLEARS.ANY`, and decode-heavy code affecting `IDQ` or DSB/MITE switch events.
