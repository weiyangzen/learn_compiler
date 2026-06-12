# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-power.json

## Purpose

`uncore-power.json` defines Emerald Rapids package control unit (`PCU`) uncore PMU aliases for perf. The 25 entries expose package-level clock ticks, package C-state residency, core C-state occupancy, frequency transition and clipping behavior, phase shedding, power/thermal limits, PROCHOT, VR hot, demotion, and transition-cycle events.

## Important APIs/data structures

The file is a JSON array of PMU event objects using perf's event schema. Observed fields are `BriefDescription`, `PublicDescription`, `EventName`, `EventCode`, `Counter`, `Unit`, `PerPkg`, and `Experimental`.

Key event groups are:

- `UNC_P_CLOCKTICKS` for PCU PCLK cycles.
- `UNC_P_PKG_RESIDENCY_C0_CYCLES`, `UNC_P_PKG_RESIDENCY_C2E_CYCLES`, and `UNC_P_PKG_RESIDENCY_C6_CYCLES` for package C-state residency.
- `UNC_P_POWER_STATE_OCCUPANCY_CORES_C0`, `UNC_P_POWER_STATE_OCCUPANCY_CORES_C3`, and `UNC_P_POWER_STATE_OCCUPANCY_CORES_C6` for core-state occupancy.
- `UNC_P_FREQ_*` aliases for AVX frequency clipping, thermal/power frequency limits, IO P minimum limits, and transition cycles.
- `UNC_P_FIVR_PS_PS*_CYCLES` and `UNC_P_MEMORY_PHASE_SHEDDING_CYCLES` for phase-shedding power behavior.
- `UNC_P_PROCHOT_*`, `UNC_P_VR_HOT_CYCLES`, `UNC_P_PMAX_THROTTLED_CYCLES`, and transition/demotion aliases for throttling and power-state diagnostics.

Every entry uses `Unit: PCU` and `PerPkg: 1`; most entries support counters `0,1,2,3`, with `UNC_P_PMAX_THROTTLED_CYCLES` limited to counter `0`.

## Control flow

The file contains no procedural control flow. Perf consumes it as a table:

1. PMU event generation imports the Emerald Rapids PCU aliases.
2. Generated perf tables expose the aliases through `perf list`.
3. Runtime event selection maps an alias to a PCU event code and counter constraint.
4. Perf reads package-scoped PCU counters and reports counts or derived rates according to the user's command.

## Dependencies

The entries depend on perf's PMU event JSON schema, Emerald Rapids model selection, and kernel support for the `PCU` uncore PMU. The semantic dependency is the hardware PCU event encoding for package power, frequency, residency, thermal, and voltage-regulator conditions.

## Integration points

This file integrates with other Emerald Rapids uncore files by exposing the package power-management side of system behavior. It is useful beside memory and interconnect events when diagnosing whether bandwidth, latency, or throughput changes correlate with package residency, frequency clipping, throttling, phase shedding, or power/thermal limits.

## Risks

Many events count cycles in specific power-management states rather than discrete incidents, so consumers must normalize against `UNC_P_CLOCKTICKS` or elapsed time before comparing systems. Experimental entries may change or be less consistently supported. Package-scoped `PCU` data can be misread as per-core data if `PerPkg` is ignored. `UNC_P_PMAX_THROTTLED_CYCLES` has a narrower counter constraint than the rest of the table, which can cause scheduling conflicts if users group it with other PCU events.

## Test/build signals

Structural validation should parse the JSON and confirm 25 entries with `Unit: PCU`. Build validation comes from successful perf PMU event table generation. Runtime checks should verify that `perf list` exposes representative aliases such as `UNC_P_CLOCKTICKS`, `UNC_P_FREQ_MAX_POWER_CYCLES`, `UNC_P_PKG_RESIDENCY_C6_CYCLES`, `UNC_P_POWER_STATE_OCCUPANCY_CORES_C0`, and `UNC_P_PROCHOT_INTERNAL_CYCLES` on Emerald Rapids systems.
