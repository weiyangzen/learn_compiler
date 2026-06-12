# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/cache.json

## Purpose

This JSON file defines Tiger Lake core PMU cache, offcore request, memory-retirement, software-prefetch, and superqueue events for perf. It provides named encodings for L1D, L2, L3 hit/miss, offcore, lock, split-access, and snoop-response measurements.

## Important APIs and Data Structures

The file is an array of 68 event records. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `MSRIndex`, `MSRValue`, `Data_LA`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Major event families include `L1D`, `L1D_PEND_MISS`, `L2_LINES_*`, `L2_RQSTS`, `MEM_INST_RETIRED`, `MEM_LOAD_RETIRED`, `MEM_LOAD_L3_HIT_RETIRED`, `OCR`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, `SQ_MISC`, and `SW_PREFETCH_ACCESS`.

## Control Flow

Perf converts each object into a named hardware event. Simple records use event code and umask directly; threshold-style records add `CounterMask` or `EdgeDetect`; offcore-response records use `MSRIndex`/`MSRValue` to program filter MSRs as well as the base selector. Sampling defaults such as `SampleAfterValue` guide event sampling periods, and `Data_LA` marks events that can expose the sampled load address.

## Dependencies

The table depends on Tiger Lake PMU encodings and on perf support for offcore response MSR filters. It also depends on the counter topology described by the sibling `counter.json` file because most core events list eligible generic counters. Offcore and OCR events require the runtime PMU to support the paired event-code/MSR-value programming model.

## Integration Points

These events are central to Tiger Lake memory-hierarchy analysis in perf. They integrate with higher-level top-down metrics, memory-latency events, frontend events for instruction-cache misses, and floating-point or pipeline events when correlating cache behavior with execution throughput. `OFFCORE_REQUESTS*` and `OCR.*` entries are the main bridge from core demand accesses to uncore or snoop-response behavior.

## Risks

Events with MSR filters are more fragile than simple selectors because the MSR value must match the documented response mask. Some aliases count related but not identical phenomena, such as L3 hit snoop classes versus generic load-retired levels. Split load/store and lock events are rare in many workloads, so zero counts may be normal. Multiplexing offcore events can distort ratios if paired counters are not collected together.

## Test/Build Signals

Build validation should parse the JSON, preserve MSR filter fields, and generate unique named events. Runtime signals include `perf list` exposing L1/L2/L3/offcore names, `perf stat` accepting offcore MSR-filtered events, cache-stress workloads moving the corresponding hit/miss counters, and software-prefetch tests increasing `SW_PREFETCH_ACCESS.*`.
