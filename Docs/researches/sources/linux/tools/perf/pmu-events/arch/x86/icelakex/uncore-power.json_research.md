# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-power.json

## Purpose
This JSON file defines 26 Ice Lake Xeon uncore Power Control Unit events for perf. The events expose package power-management behavior, including PCU clock ticks, package C-state residency, frequency clipping, thermal and power throttling, PROCHOT cycles, phase shedding, core C-state occupancy, and frequency transition cycles.

## Important APIs/data structures
The file is a JSON array of PMU event objects. Key fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, and `PublicDescription`; most entries also carry `Experimental: "1"`. All entries use `Unit: "PCU"` with `PerPkg: "1"` and counters `0,1,2,3`. Examples include `UNC_P_CLOCKTICKS`, `UNC_P_FREQ_MAX_LIMIT_THERMAL_CYCLES`, `UNC_P_PKG_RESIDENCY_C6_CYCLES`, and `UNC_P_POWER_STATE_OCCUPANCY.CORES_C0`.

## Control flow
There is no procedural control flow. Perf's build tooling reads each object as a declarative mapping from a human-readable event name to the PCU PMU encoding. At runtime, event lookup maps a user request to the encoded PCU event and unit, then the kernel uncore PMU driver programs the corresponding package-scoped PCU counter.

## Dependencies
The definitions depend on the Ice Lake Xeon PCU uncore PMU being exposed by the kernel under the unit name `PCU`. Event semantics depend on package power-management hardware, not on per-core PMUs. The clock event documents a fixed 1 GHz PCU clock, so ratios or wall-time calculations that use `UNC_P_CLOCKTICKS` depend on that hardware convention remaining accurate for this model.

## Integration points
The file is part of the `icelakex` event set used by perf's generated event tables and surfaced through `perf list`. It complements core and uncore event files by giving package-level power and residency observability, and it can feed higher-level metrics that correlate throttling, residency, or frequency-transition events with workload performance.

## Risks
Most events are marked experimental, so names and descriptions should be treated as less stable than mature events. Package-scoped PCU events can be misread as per-core behavior if `PerPkg` is ignored. Residency, occupancy, and transition events have different units of meaning; combining them without normalizing by an appropriate clock or duration can produce misleading percentages.

## Test/build signals
Build-time signals are valid JSON and successful event-table generation. Runtime signals include `perf list` exposing `UNC_P_*` events on Ice Lake Xeon systems and `perf stat` accepting representative PCU events such as `UNC_P_CLOCKTICKS`, `UNC_P_PKG_RESIDENCY_C0_CYCLES`, and `UNC_P_PROCHOT_INTERNAL_CYCLES`. On non-Ice Lake Xeon hardware, absence from `perf list` is expected.
