# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/memory.json

## Purpose

This file defines Sierra Forest memory-execution PMU events for Linux `perf`. It contains 13 core events for load-head-at-retirement categories, memory-ordering machine clears, misaligned page splits, and demand data/RFO offcore response events for L3 misses and local or remote DRAM.

## Important APIs/data structures

The file is an array of event objects. Key fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`. Several offcore-response events include `MSRIndex` and `MSRValue`, which specify auxiliary MSR programming needed for the selected response filter.

## Control flow

This is data-only input. Perf's pmu-events tooling parses the objects into event metadata. Runtime event selection resolves names such as `LD_HEAD.*` or `OCR.DEMAND_DATA_RD.*` to core PMU settings, and perf/kernel code handles the actual counter and MSR programming.

## Dependencies

The file depends on Sierra Forest core PMU and offcore-response encodings. It depends on kernel perf support for programming the MSR filters listed by `MSRIndex` and `MSRValue`. The load-head and offcore semantics also depend on Intel model-specific definitions and platform memory topology.

## Integration points

The events integrate with memory-bound analysis in `perf stat` and sampling workflows. `LD_HEAD.*` events help classify the reason a load was blocking at retirement, while `OCR.*` events connect cache-miss requests to local or remote DRAM behavior. These events are natural companions to cache and pipeline top-down events.

## Risks

Offcore-response events are topology-sensitive and can be misinterpreted on systems with different NUMA, snoop, or memory-controller configurations. Entries that require MSR filters have a higher integration risk than simple event-code/mask events. Mixing load-head categories with offcore request counts can produce invalid ratios if denominators are not chosen carefully.

## Test/build signals

Build signals are JSON validity and successful generated table creation. Runtime signals include `perf list` visibility and `perf stat` smoke tests for `LD_HEAD.ANY_AT_RET`, `MACHINE_CLEARS.MEMORY_ORDERING`, and an `OCR.*` event. MSR-filtered entries should be tested for both successful programming and clear failure on unsupported kernels.
