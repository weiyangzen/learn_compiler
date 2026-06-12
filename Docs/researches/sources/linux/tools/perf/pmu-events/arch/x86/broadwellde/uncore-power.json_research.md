# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/uncore-power.json

## Purpose

`uncore-power.json` defines 57 Broadwell-DE PCU (`Power Control Unit`) uncore PMU events for perf. The events expose package-level power-management and residency signals such as PCU clock ticks, per-core C-state transition cycles, per-core demotion counts, frequency-limit cycles, package C-state residency, power-state occupancy, PROCHOT cycles, memory phase shedding, voltage regulator hot cycles, and ring gear-voltage transitions. This file is declarative PMU event data.

## Important APIs/Data Structures

The file is a JSON array of event objects. The schema fields used here are:

- `EventName`: perf alias, mostly beginning with `UNC_P_`, such as `UNC_P_CLOCKTICKS`, `UNC_P_CORE0_TRANSITION_CYCLES`, `UNC_P_FREQ_MAX_POWER_CYCLES`, or `UNC_P_PKG_RESIDENCY_C6_CYCLES`.
- `EventCode`: hardware selector for events that need an explicit code.
- `Filter`: selector string used by the three `UNC_P_POWER_STATE_OCCUPANCY.*` entries, with values `occ_sel=1`, `occ_sel=2`, and `occ_sel=3`.
- `Counter`: supported counters, consistently `0,1,2,3`.
- `Unit`: always `PCU`, tying events to the Broadwell-DE power-control uncore PMU.
- `PerPkg`: always `1`, reflecting package-level power management state.
- `BriefDescription` and usually `PublicDescription`: descriptions consumed by perf event listing and documentation.

Notable families are per-core transition-cycle aliases for cores 0 through 17, per-core C-state demotion aliases for cores 0 through 17, package residency aliases for C0/C1E/C2E/C3/C6/C7, and the filtered `UNC_P_POWER_STATE_OCCUPANCY` aliases for core C0/C3/C6 occupancy.

## Control Flow

There is no internal control flow. Perf consumes the table as follows:

1. The Broadwell-DE PMU event generation path parses this JSON array.
2. Each object becomes a named alias in the generated event table.
3. At runtime, selecting an alias programs the PCU uncore PMU with its event code or filter, counter constraints, unit, and package scope.

Most entries are one-to-one aliases with unique event codes. The `UNC_P_POWER_STATE_OCCUPANCY` group differs because three aliases share the same conceptual event family and select occupancy states through the `Filter` field rather than a `UMask`.

## Dependencies

The file depends on perf's PMU events JSON schema and Broadwell-DE PCU PMU support. It also depends on correct hardware definitions for PCU event codes and occupancy filters. The `Filter` values require downstream perf tooling to preserve and encode filter strings for the PCU PMU; treating the file like a simple event-code/umask-only table would lose those variants.

## Integration Points

The integration path is through `tools/perf/pmu-events` generation and perf's alias lookup for Broadwell-DE. `Unit: PCU` must align with the PMU unit name used by Linux perf for the package power-control block. `PerPkg: 1` matters because PCU events describe package-level control state, even when an alias references an individual core's transition or demotion signal. Public descriptions become user-facing help in perf listing output.

## Risks

Core-indexed aliases are easy to misorder because core numbers are embedded in both `EventName` and `EventCode`. Any missing core or wrong code would cause a specific core's transition or demotion accounting to be wrong while the file still parses. The `Filter` field is a special-case risk: validation must ensure those entries are not expected to have `UMask`, and consumers must support filter encoding. Power-management counters can be platform-policy dependent, so valid events may not produce intuitive values under every BIOS or workload configuration.

## Test/Build Signals

Basic validation should parse the JSON and confirm the 57-event array. In the inspected source all entries have `Unit: PCU`, the field set is `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Filter`, `PerPkg`, `PublicDescription`, and `Unit`, and exactly three entries use `Filter`. Build validation comes from successful perf PMU event table generation. Runtime confidence comes from `perf list` showing the PCU aliases for Broadwell-DE and, on target hardware, successful counting of representative clock, residency, per-core, and filtered occupancy events.
