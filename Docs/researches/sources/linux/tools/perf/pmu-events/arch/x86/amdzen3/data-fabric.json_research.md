# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen3/data-fabric.json

## Purpose

This file defines Zen 3 data fabric PMU events for perf. The events cover remote outbound data by controller and DRAM channel data by controller, giving package-level visibility into memory and fabric traffic outside the core PMU.

## Important APIs/Data Structures

The file is a JSON array of `DFPMC` event descriptors. Common fields are `EventName`, `EventCode`, `UMask`, `PublicDescription`, `PerPkg`, and `Unit`. `PerPkg: 1` indicates package-scoped counting. The event families are `remote_outbound_data_controller_0` through `_3` and `dram_channel_data_controller_0` through `_7`.

## Control Flow

There is no in-file execution. Perf's pmu-events generator reads the descriptors and generates event aliases for the data fabric PMU. At runtime, perf resolves the alias, chooses the `DFPMC` PMU unit, and programs the package-level counter for the selected controller or channel mask.

## Dependencies

The file depends on AMD Zen 3 data fabric event encodings and perf support for uncore `DFPMC` units. Derived data-fabric metrics in recommended files can reference these names to summarize remote link and DRAM traffic.

## Integration Points

The file integrates with perf's uncore PMU handling. It complements core and cache events by exposing package and fabric traffic that is not visible through per-core counters. The recommended Zen 3 metrics use these inputs for remote link and NPS/DRAM-oriented measurements.

## Risks

The events are package-scoped, so treating them as per-thread or per-core counters would mislead consumers. Controller numbering and channel numbering are topology-sensitive, and the JSON only supplies aliases, not topology discovery. Missing or incorrect `Unit: DFPMC` would route events to the wrong PMU type.

## Test/Build Signals

Signals include valid JSON, successful pmu-events generation, `perf list` showing `DFPMC` events, and `perf stat` accepting controller and channel events on Zen 3 systems with data fabric PMU support.
