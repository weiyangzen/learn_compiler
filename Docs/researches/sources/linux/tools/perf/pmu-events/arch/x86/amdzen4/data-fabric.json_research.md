# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/data-fabric.json

## Purpose

This file defines Zen 4 data fabric PMU events for perf. It provides package-level `DFPMC` aliases for local and remote processor read/write data beats, socket interface inbound and outbound data beats, upstream I/O read and write beats, and outbound link traffic.

## Important APIs/Data Structures

The file is a JSON array of `DFPMC` descriptors using `EventName`, `EventCode`, `UMask`, `PublicDescription`, `PerPkg`, and `Unit`. Event names encode topology dimensions such as local versus remote socket, read versus write, CS index, CCM index, IOM index, interface index, and link index.

## Control Flow

The JSON is parsed by perf's event generation tooling. Generated aliases point to data fabric PMU encodings. At runtime, perf selects the `DFPMC` unit, applies the mask for the requested channel or endpoint, and reports package-level fabric traffic counts.

## Dependencies

The descriptors depend on Zen 4 data fabric PMU definitions, perf support for AMD uncore PMUs, and correct interpretation of package-scoped counters. Recommended metrics use these names to derive local and remote CPU data, DMA data, socket inbound/outbound, and all-link outbound traffic.

## Integration Points

This file is the raw event source for Zen 4 fabric and bandwidth metrics. It complements memory-controller events by showing fabric movement around processors, socket interfaces, I/O masters, and links rather than DRAM command counts.

## Risks

The large matrix of similarly named events is prone to copy/paste mask errors. Counts are package-level and topology-dependent, so aggregation across sockets or systems with different link and channel layouts needs care. Missing `PerPkg` or `Unit: DFPMC` would misrepresent the scope or target PMU.

## Test/Build Signals

Signals include JSON parse success, generated event tables, `perf list` exposing `DFPMC` aliases, and runtime checks on Zen 4 systems using memory, remote socket, and DMA-heavy workloads to exercise local and remote fabric counters.
