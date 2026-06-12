# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/uncore-power.json

## Purpose

This file defines HaswellX power control unit (`PCU`) uncore events for Linux `perf`. It contains 62 event descriptors for package power and frequency behavior, including PCU clock ticks, per-core C-state transition cycles, per-core C-state demotions, frequency band cycles, frequency limit cycles, package residency cycles, PROCHOT cycles, voltage-regulator hot cycles, memory phase shedding, and UFS transitions.

The events expose package power-management behavior through symbolic names such as `UNC_P_CLOCKTICKS`, `UNC_P_FREQ_MAX_POWER_CYCLES`, and `UNC_P_PKG_RESIDENCY_C6_CYCLES`.

## Important APIs/Data Structures

The JSON array contains one PMU event object per event. Important fields are:

- `EventName`: symbolic PCU event name, generally `UNC_P_*`.
- `EventCode`: hardware event selector for most events. `UNC_P_CLOCKTICKS` is named without an explicit event code in this file.
- `Counter`: allowed counters, consistently `0,1,2,3`.
- `Unit`: always `PCU`.
- `PerPkg`: always `1`, matching package-level uncore power behavior.
- `Filter`: present on `UNC_P_POWER_STATE_OCCUPANCY.CORES_C0`, `.CORES_C3`, and `.CORES_C6` with `occ_sel=1`, `occ_sel=2`, and `occ_sel=3`.
- `BriefDescription` and `PublicDescription`: user-facing descriptions.

The file is dominated by repeated per-core entries for cores 0 through 17: `UNC_P_CORE*_TRANSITION_CYCLES` and `UNC_P_DEMOTIONS_CORE*`. Other families represent package-level residency and frequency-control conditions.

## Control Flow

This file is declarative PMU metadata. Perf's flow is:

1. Parse the HaswellX PCU event objects during PMU event table generation.
2. Associate `UNC_P_*` names with `PCU` unit events and package-level constraints.
3. At runtime, configure PCU counters using the event code and optional filter.
4. Report counts with descriptions that distinguish cycles, transitions, demotions, and occupancy selectors.

The `Filter` field is a notable control input for power-state occupancy events. It selects which core power state occupancy is measured without changing the general event family name.

## Dependencies

The file depends on the perf PMU event JSON schema, HaswellX architecture mapping, and kernel uncore support for the `PCU` PMU. It also depends on correct hardware encodings for per-core event codes from core 0 through core 17 and PCU filter syntax such as `occ_sel`.

Descriptions assume the PCU clock is fixed at 800 MHz for `UNC_P_CLOCKTICKS`, which affects wall-time interpretations.

## Integration Points

The file integrates with:

- Perf event table generation and validation.
- Perf list output for HaswellX power-management events.
- Runtime perf event lookup for the `PCU` unit.
- Analysis workflows that calculate package residency, C-state transition cost, frequency capping causes, and thermal or voltage-regulator limits.
- Adjacent HaswellX uncore files, which together describe package-level behavior across I/O, memory, and power units.

## Risks

Repeated per-core event definitions are prone to numbering drift. A mismatch between `EventName` core number and `EventCode` would silently attribute transition or demotion activity to the wrong core.

The file mixes cycle counters, occurrence counters, and occupancy-filtered events. Higher-level tooling must not aggregate these without preserving semantics. Package-level events may also be confusing when displayed alongside per-core event names because the `Unit` remains `PCU` and `PerPkg` is set for every entry.

Filter syntax is another risk. If perf's parser or kernel PMU driver does not support the expected `occ_sel` filter, the three power-state occupancy events will fail or measure the wrong state.

## Test/Build Signals

The file parsed successfully with `jq`, contains 62 event objects, and all objects use the `PCU` unit. Three entries contain `Filter` fields for power-state occupancy selection. Build/test signals include successful PMU event generation, no schema rejection for the filter strings, and expected `perf list` output for `UNC_P_CLOCKTICKS`, per-core transition/demotion events, package residency events, and frequency-limit cycle events.

