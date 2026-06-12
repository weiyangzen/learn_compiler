# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-power.json

## Purpose

`uncore-power.json` defines 25 Cascade Lake Xeon package-control-unit (`PCU`) uncore PMU events for power, residency, frequency, throttling, and power-state transitions. The file is declarative metadata used by perf to expose package-level power-management events as named aliases.

## Important APIs/data structures

The top-level JSON value is an array of event objects. Every entry uses `Unit: PCU`, `PerPkg: 1`, and programmable counters `0,1,2,3`. Core fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, optional `PublicDescription`, and the uncore scoping fields.

Event names use the `UNC_P_` prefix. Representative records include `UNC_P_CLOCKTICKS`, `UNC_P_CORE_TRANSITION_CYCLES`, `UNC_P_DEMOTIONS`, `UNC_P_FREQ_TRANS_CYCLES`, `UNC_P_FREQ_MAX_LIMIT_THERMAL_CYCLES`, `UNC_P_FREQ_MAX_POWER_CYCLES`, `UNC_P_MEMORY_PHASE_SHEDDING_CYCLES`, package residency events for C0/C2E/C3/C6, `UNC_P_POWER_STATE_OCCUPANCY.*`, `UNC_P_PROCHOT_*`, `UNC_P_PMAX_THROTTLED_CYCLES`, and `UNC_P_VR_HOT_CYCLES`.

## Control flow

This JSON has no local functions or branches. Perf's event-generation path reads each object, associates it with the Cascade Lake Xeon CPU model, and emits an alias table entry for the PCU PMU. Runtime flow is table-driven: perf resolves a requested `UNC_P_*` alias to the PCU event code, umask, counter list, and package-level aggregation semantics.

## Dependencies

The file depends on valid perf pmu-events JSON syntax, the x86 model map that selects Cascade Lake Xeon event data, and kernel/perf support for the PCU uncore PMU. It also depends on the hardware definition of PCU events for package residency, thermal limits, power limits, FIVR power-state cycles, PROCHOT signaling, and transition cycles.

## Integration points

The file integrates with the perf PMU event-map build and with `perf list`/`perf stat` alias resolution. `Unit: PCU` routes events to package-control-unit PMU devices; `PerPkg: 1` communicates that these are package-scope uncore counters. Descriptions become user-facing help text, so they are part of perf's command-line documentation surface.

## Risks

Power-management events are sensitive to platform firmware, package power policy, and SKU behavior, so a valid event may still be unavailable or hard to interpret on some systems. Incorrect `UMask` values can silently report the wrong residency or throttling condition. Since all entries target a small set of PCU counters, collecting many of these events together may cause multiplexing or scheduling constraints. Experimental markings should be preserved where present so users know which aliases have less stable semantics.

## Test/build signals

The file should parse as JSON with 25 objects, all declaring `Unit: PCU`, `PerPkg: 1`, and `Counter: 0,1,2,3`. A perf tools build should generate x86 PMU event tables without schema errors. Runtime validation on Cascade Lake Xeon hardware should check that `perf list` exposes representative events such as `UNC_P_CLOCKTICKS`, `UNC_P_FREQ_TRANS_CYCLES`, and `UNC_P_POWER_STATE_OCCUPANCY.*`, and that `perf stat -e` can open them on the PCU PMU.
