# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/cache.json

## Purpose

This file defines Sierra Forest cache and memory-hierarchy PMU events for Linux `perf`. It contains 63 core events covering L1 dirty evictions, L2 line fills and requests, longest-latency-cache references/misses, memory-bound stall classifications, retired memory uops, L3 miss response categories, and selected top-down frontend cache pressure.

## Important APIs/data structures

The top-level structure is an event-object array. Key fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`. Some precise or constrained events include `MSRIndex`, `MSRValue`, or `Data_LA`. Major event families include `L2_LINES_IN`, `L2_REQUEST`, `LONGEST_LAT_CACHE`, `MEM_BOUND_STALLS_LOAD`, `MEM_UOPS_RETIRED`, `MEM_LOAD_UOPS_RETIRED`, and `OCR`.

## Control flow

There is no executable control flow. The pmu-events generator reads each object and produces metadata for Sierra Forest core PMU event lookup. Runtime selection flows from a user-provided symbolic event name through perf's event table to a core PMU encoding, then to kernel counter programming.

## Dependencies

The file depends on Sierra Forest PMU encodings and perf's x86 event JSON schema. It shares counter resources with other core PMU events and relies on kernel support for any additional MSR programming required by entries with `MSRIndex` and `MSRValue`. Descriptions depend on Intel's model-specific event definitions.

## Integration points

These events feed `perf list`, `perf stat`, and memory/cache profiling workflows. They integrate with top-down analysis by providing direct counters for cache misses, scheduler blocks, load latency buckets, L3 miss location/response, and memory uop retirement. Tools that compute memory-bound or cache-bound summaries may select these names directly.

## Risks

Events with response categories such as `OCR.*` are easy to misread because response classification depends on platform topology and snoop behavior. MSR-qualified events require exact auxiliary programming and may fail if kernel support is incomplete. Some events represent cycles or stalls while others represent operations, so derived ratios need compatible denominators.

## Test/build signals

Build-time validation is successful JSON parsing and generated pmu-events output. Runtime checks should include `perf list` visibility on Sierra Forest and smoke counts for representative L2, LLC, retired-load, and OCR events. For MSR-qualified events, tests should verify that perf either programs the required MSRs or reports a clear unsupported-event failure.
