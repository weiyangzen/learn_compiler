# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-power.json

## Purpose

This file defines Sapphire Rapids uncore power-control-unit events for Linux `perf`. It contains 25 package-level `PCU` events for clock ticks, power-state residency, frequency clipping, thermal/power throttling, and transition cycles. The JSON lets perf users select these power-management counters by symbolic names such as `UNC_P_CLOCKTICKS` and `UNC_P_VR_HOT_CYCLES`.

## Important APIs/data structures

The top-level data structure is an array of event objects. Common fields are `EventName`, `EventCode`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, `PerPkg`, and `Experimental`. All entries target the `PCU` unit. The `Counter` field enumerates programmable counter slots, while `PerPkg` records package-level counting semantics.

## Control flow

The file has no executable branches. Perf's pmu-events build path reads the JSON, converts each event object into generated event metadata, and later resolves symbolic `UNC_P_*` names when users list or select events. Runtime control is handled by perf and the kernel PMU driver after the metadata has mapped the name to a PCU unit/event encoding.

## Dependencies

The table depends on Sapphire Rapids PCU PMU support in the kernel and on perf's x86 pmu-events parser. It also depends on package-scope uncore handling because the events describe socket/package power behavior rather than per-core activity. Descriptions and event codes must align with the Intel Sapphire Rapids uncore PMU specification.

## Integration points

The events integrate with `perf list` output, `perf stat -e UNC_P_*`, and higher-level power or frequency diagnostics built on perf. They complement core pipeline events by showing package power-state occupancy, AVX-related frequency clipping, PROCHOT cycles, PMAX throttling, and VR-hot cycles.

## Risks

Twenty-two entries are marked `Experimental`, so metrics and availability may vary by stepping, SKU, kernel support, or future table updates. Power and residency events can be misinterpreted if consumers aggregate them like per-core counters. Because all entries are package-scoped, tooling needs to avoid double counting when multiple CPUs in the same package are selected.

## Test/build signals

Build-time signals are valid JSON and successful pmu-events generation. Runtime signals include `perf list` showing `UNC_P_*` events on Sapphire Rapids and `perf stat` returning counts for simple events such as `UNC_P_CLOCKTICKS`. Tests should also verify that package aggregation is sensible and that unavailable experimental counters produce clear perf errors.
