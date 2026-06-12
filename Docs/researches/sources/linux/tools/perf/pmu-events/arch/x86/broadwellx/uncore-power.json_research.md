# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-power.json

## Purpose

This file is the Broadwell-X perf PMU event table for package-control-unit (`PCU`) uncore power, frequency, residency, thermal, and C-state transition events. It gives perf named events for PCU clockticks, per-core C-state transition and demotion signals, frequency-limit cycles, package C-state residency, power-state occupancy, PROCHOT, VR hot, memory phase shedding, UFS ring gear-voltage transitions, and related control events.

The file is declarative JSON data. Perf consumes it so users can request PCU events such as `UNC_P_CLOCKTICKS`, `UNC_P_FREQ_MAX_POWER_CYCLES`, `UNC_P_PKG_RESIDENCY_C6_CYCLES`, or `UNC_P_DEMOTIONS_CORE17` without hand-encoding Broadwell-X PCU event selectors.

## Important APIs and Data Structures

The top-level data structure is a JSON array containing 57 event objects. Every object has `EventName`, `BriefDescription`, `Counter`, `PerPkg`, `PublicDescription`, and `Unit`; all entries use `Unit: PCU` and `PerPkg: 1`.

Important fields are:

- `EventName`: perf-visible PCU event name in the `UNC_P_*` namespace.
- `Unit`: always `PCU`, selecting the package control uncore PMU.
- `EventCode`: hardware event selector. It is present on 56 records; `UNC_P_CLOCKTICKS` omits it.
- `Counter`: allowed programmable counter indexes, always `0,1,2,3` in this file.
- `Filter`: present on the three `UNC_P_POWER_STATE_OCCUPANCY.*` records to select `filter_state=0x0`, `0x3`, or `0x6`.
- `PublicDescription`: present on every record and supplies the meaning of residency, transitions, throttling, and limit-cycle counts.

The repeated per-core families are `UNC_P_CORE0_TRANSITION_CYCLES` through `UNC_P_CORE17_TRANSITION_CYCLES` and `UNC_P_DEMOTIONS_CORE0` through `UNC_P_DEMOTIONS_CORE17`. Other families cover frequency max/min constraints, package residency C0/C1E/C2E/C3/C6/C7, power-state occupancy for cores in C0/C3/C6, thermal/power hot signals, and aggregate transition cycles.

## Control Flow

There is no executable control flow. Perf uses the file through a data-driven lookup path:

1. The pmu-events generator parses Broadwell-X JSON tables.
2. The PCU event descriptors from this file become generated perf metadata.
3. A user-selected event name resolves to a descriptor with `Unit: PCU`.
4. Perf programs the PCU uncore PMU with the descriptor's `EventCode`, counter list, and `Filter` where present.
5. The resulting counter reports package-level power-control or residency activity.

The file's only conditional behavior is declarative. The three `UNC_P_POWER_STATE_OCCUPANCY` events share `EventCode: 0x80` and are separated by `Filter` state values. Per-core transition and demotion events use event-code ranges to select the target core number.

## Dependencies

This table depends on the Linux perf pmu-events schema and Broadwell-X PCU PMON definitions. The event-code assignments must match the PCU hardware, especially the contiguous per-core transition and demotion ranges and the filter states for power-state occupancy.

It depends on perf recognizing `PCU` as a Broadwell-X uncore unit and preserving `Filter` metadata during event generation. It also depends on package-level uncore semantics, because every event has `PerPkg: 1`.

## Integration Points

The file integrates with the Broadwell-X event map generated under `tools/perf/pmu-events`. It contributes the uncore power topic for listing and selecting package power-management events in perf.

`Unit` binds events to the PCU PMU, `Counter` gives the scheduler the allowed counters, `Filter` configures state-specific power occupancy events, and `PublicDescription` carries user-facing interpretation details. PCU clockticks are especially important as a wall-time-like baseline because the description states the PCU runs from a fixed 1 GHz clock.

## Risks

Per-core events are repetitive and therefore vulnerable to off-by-one event-code or name mistakes. The transition-cycle family uses `0x60` through `0x71` for cores 0 through 17, while the demotion family uses `0x30` through `0x41`. A swapped name or code would silently attribute activity to the wrong core.

The `UNC_P_POWER_STATE_OCCUPANCY.*` records share the same event code and differ by filter only. Dropping or changing `filter_state` would make the event name misleading while the JSON remains valid.

`UNC_P_CLOCKTICKS` intentionally omits `EventCode`; treating that as an accidental omission could damage the clock baseline event. Conversely, adding event-code-like fields without hardware support would be misleading.

Power, residency, and throttling counters can be easy to overinterpret. Some events count cycles in a condition rather than transitions, and all are package-scoped PCU views rather than per-process measurements.

## Test and Build Signals

`jq empty sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-power.json` succeeds, confirming JSON syntax.

Structural signals from the current file:

- 57 event objects.
- 57 `PCU` unit entries.
- 57 records with `EventName`, `BriefDescription`, `Counter`, `PerPkg`, `PublicDescription`, and `Unit`.
- 56 records with `EventCode`; `UNC_P_CLOCKTICKS` is the exception.
- 3 records with `Filter`, all in `UNC_P_POWER_STATE_OCCUPANCY.*`.
- 18 per-core transition-cycle records.
- 18 per-core demotion records.
- All records have `Counter: 0,1,2,3` and `PerPkg: 1`.

Future validation should include JSON parsing, perf pmu-events generation, checking that per-core event-code ranges still align with event names, and verifying that the three power-state occupancy filters remain distinct.
