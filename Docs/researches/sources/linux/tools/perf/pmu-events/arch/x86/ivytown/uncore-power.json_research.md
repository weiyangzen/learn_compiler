# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/uncore-power.json

## Purpose

This file defines IvyTown uncore power-control-unit (`PCU`) events for perf. It describes package-level power and frequency management observations, including PCU clock ticks, per-core C-state transition cycles, delayed deep-C-state aborts, demotions, frequency band residency, package C-state residency, PROCHOT cycles, voltage transitions, memory phase shedding, and VR hot cycles.

## Important APIs/data structures

The file is a JSON array of 74 event descriptors. The common fields are `EventName`, `EventCode`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, and optional `PublicDescription`; some entries also use `Filter`.

All entries use `Unit: "PCU"` and `PerPkg: "1"`. The event families include `UNC_P_CLOCKTICKS`, `UNC_P_CORE*_TRANSITION_CYCLES`, `UNC_P_DELAYED_C_STATE_ABORT_CORE*`, `UNC_P_DEMOTIONS_CORE*`, `UNC_P_FREQ_*`, `UNC_P_PKG_C_STATE_RESIDENCY_*`, `UNC_P_POWER_STATE_OCCUPANCY.*`, `UNC_P_PROCHOT_*`, and `UNC_P_VOLT_TRANS_CYCLES_*`.

`UNC_P_CLOCKTICKS` is an important baseline event because its public description states that PCU pclk is a fixed 800 MHz clock, making it useful for wall-time-style normalization.

## Control flow

The source is declarative. Perf parses the event list and later programs PCU counters based on the selected event's code and optional filter. The per-core families are represented as separate event names rather than generated loops, so core index selection happens through the event name itself.

Frequency, voltage, C-state, and thermal events all become raw counter configurations. Any ratio or residency percentage must be computed by the user or a separate metric definition using these raw cycle counts and a suitable time base.

## Dependencies

The metadata depends on the perf pmu-events schema and IvyTown PCU PMU support. It assumes the PCU uncore block exposes four generic counters and that event codes for cores 0 through 14 are valid on this platform. The package-scope semantics depend on `PerPkg`.

## Integration points

The file integrates with perf's event discovery and runtime event programming for IvyTown package power-management analysis. It complements memory-controller power events from `uncore-memory.json` and derived power/residency metrics that normalize PCU cycles by clock or TSC-like time bases.

## Risks

The event set is package-level and PCU-specific, so interpreting counts as per-thread or per-process activity would be wrong. Core-indexed entries stop at core 14; that reflects the table's target hardware and should not be generalized to other CPU families.

Some events count cycles in a power-management condition, while others count aborts, demotions, or transitions. Derived analysis must preserve those units. Filtered events are also sensitive to perf's parser correctly carrying the `Filter` field into the generated PMU table.

## Test/build signals

A basic validation signal is that the file parses as 74 JSON entries with `Unit: "PCU"`. Perf's pmu-events build should accept optional `Filter` fields and preserve package scope. Runtime signals include `perf list` exposing `UNC_P_*` events on IvyTown and `perf stat` producing nonzero `UNC_P_CLOCKTICKS` while counters are enabled.
