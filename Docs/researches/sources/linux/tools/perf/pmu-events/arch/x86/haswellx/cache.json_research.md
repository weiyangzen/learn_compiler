# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/cache.json

## Purpose

`cache.json` defines Haswell Xeon cache and memory-hierarchy PMU events. It covers L1 data replacements and pending misses, L2 line movement and request outcomes, lock cycles, last-level cache references and misses, offcore responses, and split loads.

## Important APIs/Data Structures

The file is a JSON array of event descriptors. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`; optional fields include `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, and `Errata`. Key families include `L1D.*`, `L1D_PEND_MISS.*`, `L2_DEMAND_RQSTS.*`, `L2_LINES_IN.*`, `L2_LINES_OUT.*`, `L2_RQSTS.*`, `L2_TRANS.*`, `LOCK_CYCLES.*`, `LONGEST_LAT_CACHE.*`, `OFFCORE_RESPONSE.*`, and split-load events.

## Control Flow

Perf reads the array during PMU event generation and emits event lookup data for Haswell Xeon. Runtime selection programs a core PMU counter with the listed event code, unit mask, counter constraints, and modifiers. Offcore response entries also require the listed MSR filter values to be programmed alongside the event selector.

## Dependencies

The descriptors depend on Haswell Xeon core PMU encodings, offcore response MSR support, PEBS and load-address sampling where marked, and perf handling for `AnyThread` and `CounterMask` attributes. Metrics and manual cache analysis depend on these names for L1, L2, LLC, and offcore behavior.

## Integration Points

This file is the Haswell Xeon cache-event catalog consumed by perf's generated x86 PMU maps. It integrates with cache and memory metrics by exposing request hit/miss breakdowns, pending-miss pressure, L2 transaction classes, LLC references, and offcore L3 miss response categories.

## Risks

Many cache events share event codes and are differentiated only by masks and modifiers, making transcription errors hard to detect from build success alone. Offcore response events require correct `MSRIndex` and `MSRValue`; otherwise perf may count the wrong traffic class. `AnyThread` variants and fixed counter constraints can affect scheduling on SMT workloads.

## Test/Build Signals

Signals include valid JSON, successful event table generation, `perf list` showing Haswell Xeon cache events, and `perf stat` accepting representative L1D, L2, LLC, and offcore events. Hardware checks should include cache-miss-heavy workloads, offcore response programming, and PEBS/load-address sampling for events that advertise those capabilities.
