# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/uncore-power.json

## Purpose

This file defines 39 Jaketown package control unit (`PCU`) uncore PMU events for power, frequency, voltage, thermal, and C-state management. The events measure PCU clock ticks, per-core C-state transition cycles and demotions, uncore frequency residency/limits, power-state occupancy, PROCHOT/VR-hot cycles, voltage transitions, and memory phase shedding.

The table gives perf aliases for understanding package power-management decisions and residency. It is package-scoped metadata for the PCU, not executable logic.

## Important APIs/Data Structures

The file is a JSON array of perf PMU event records:

- `EventName`: aliases such as `UNC_P_CLOCKTICKS`, `UNC_P_CORE0_TRANSITION_CYCLES`, `UNC_P_FREQ_BAND2_CYCLES`, `UNC_P_FREQ_MAX_POWER_CYCLES`, `UNC_P_POWER_STATE_OCCUPANCY.CORES_C6`, and `UNC_P_VR_HOT_CYCLES`.
- `EventCode`: hardware selector for all non-clock events.
- `Filter`: present on `UNC_P_POWER_STATE_OCCUPANCY.CORES_C0`, `.CORES_C3`, and `.CORES_C6`, with `occ_sel=1`, `occ_sel=2`, and `occ_sel=3`.
- `Counter`: always `0,1,2,3`.
- `Unit`: always `PCU`.
- `PerPkg`: always `1`.
- `BriefDescription` and `PublicDescription`: descriptions for perf listing and documentation.

Important event families are per-core transition cycle events (`UNC_P_CORE0_TRANSITION_CYCLES` through `UNC_P_CORE7_TRANSITION_CYCLES`), per-core demotion counts (`UNC_P_DEMOTIONS_CORE0` through `UNC_P_DEMOTIONS_CORE7`), configurable frequency bands (`UNC_P_FREQ_BAND0_CYCLES` through `UNC_P_FREQ_BAND3_CYCLES`), upper/lower frequency limit causes, package power-state occupancy, and voltage/thermal protection events.

## Control Flow

The file has no procedural control flow. Perf consumes it as metadata:

1. Parse each JSON event object.
2. Register the alias under the Jaketown `PCU` PMU.
3. Encode `EventCode` and any `Filter` value into the event configuration expected by the PCU PMU.
4. Enforce the declared counter set.
5. Present descriptions in user-facing event listings.

Some descriptions mention runtime modifiers such as edge detect and inversion for frequency and residency interpretation. Those are perf/hardware configuration choices made by the user or perf, not branches in the JSON data.

## Dependencies

The file depends on perf's PMU event JSON schema, support for the `Filter` field, and a Jaketown PCU PMU that recognizes these event codes and occupancy selectors.

Hardware dependencies include the PCU fixed 800 MHz clock, per-core C-state transition machinery, configurable frequency-band filters, uncore frequency control algorithms, PROCHOT/VR-hot signaling, and voltage transition tracking.

## Integration Points

Perf integrates these aliases into the generated Jaketown event database. `perf list` should expose PCU events, and `perf stat` can use them to correlate workload behavior with package power management.

This file is analytically connected to memory and interconnect event files. Power-state, frequency-limit, and throttling events can explain changes in memory-controller throughput, interconnect traffic, or observed stall behavior.

## Risks

The `Filter` field is essential for `UNC_P_POWER_STATE_OCCUPANCY.*`. Dropping it would make the C0/C3/C6 aliases indistinguishable or incorrect even if their event code is valid.

Frequency band events are described as configurable thresholds. Without the correct threshold setup, counts may not mean what a user expects. Edge detect and inversion can also change interpretation.

Several per-core events are repeated with adjacent event codes. Copy/paste or generation errors in core numbering would be easy to miss because descriptions are intentionally similar.

`PerPkg: 1` means these are package-level PCU events. Treating them as per-thread or per-core counts would be a measurement error.

## Test/Build Signals

The file parses with `jq`, contains 39 records, and all records use `Unit: PCU`, `PerPkg: 1`, and `Counter: 0,1,2,3`.

Build validation should verify that the PMU event generator preserves the `Filter` fields for `UNC_P_POWER_STATE_OCCUPANCY.CORES_C0`, `.CORES_C3`, and `.CORES_C6`.

Runtime smoke tests on supported hardware should include `UNC_P_CLOCKTICKS`, one per-core transition event, one frequency-band event, one frequency-limit event, one occupancy event with a filter, and a thermal/protection event such as `UNC_P_PROCHOT_INTERNAL_CYCLES` or `UNC_P_VR_HOT_CYCLES`.
