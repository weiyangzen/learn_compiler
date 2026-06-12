# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/uncore-power.json

## Purpose

This file defines Granite Rapids PCU uncore power-management events for Linux perf. It is a compact JSON array of 11 descriptors covering PCU clockticks, frequency limit cycles, frequency transition cycles, package C-state residency, core C-state occupancy, and PROCHOT thermal signals.

The purpose is to expose package-level power and throttling state through named perf events.

## Important APIs/Data Structures

Each object is a PMU event descriptor. Important fields are:

- `EventName`: `UNC_P_*` alias for PCU events.
- `EventCode`: hardware event selector; this file does not use `UMask`.
- `Counter`: always `0,1,2,3`.
- `Unit`: always `PCU`.
- `PerPkg`: package-level event marker.
- `PublicDescription`: present on every entry and provides detailed user-facing semantics.
- `Experimental`: present on most entries except core, commonly used events such as `UNC_P_CLOCKTICKS`, `UNC_P_POWER_STATE_OCCUPANCY_CORES_C0`, and `UNC_P_POWER_STATE_OCCUPANCY_CORES_C6`.

Key events include `UNC_P_CLOCKTICKS`, `UNC_P_FREQ_MAX_LIMIT_THERMAL_CYCLES`, `UNC_P_FREQ_MAX_POWER_CYCLES`, `UNC_P_FREQ_TRANS_CYCLES`, `UNC_P_PKG_RESIDENCY_C2E_CYCLES`, `UNC_P_PKG_RESIDENCY_C6_CYCLES`, core C-state occupancy events, and internal/external PROCHOT cycles.

## Control Flow

The file is declarative. Perf maps a requested `UNC_P_*` name to the PCU unit and event code, then programs a package-level PCU counter. Because no `UMask` values are present, alias selection is simpler than in the memory or interconnect files.

Some descriptions mention use with edge detect, invert, thresholding, or occupancy triggering. Those are runtime perf/hardware configuration possibilities layered on top of these base event aliases.

## Dependencies

The file depends on the Granite Rapids PCU uncore PMU and perf's schema support for `Unit`, `PerPkg`, and descriptive metadata. Correct interpretation also depends on PCU clock semantics; the `UNC_P_CLOCKTICKS` public description states that PCU pclk is fixed at 1 GHz and can be used as a wall-time-like reference.

## Integration Points

The descriptors integrate with perf's generated x86 Granite Rapids event tables and the kernel's PCU uncore PMU devices. They are useful integration points for power-aware performance analysis, especially when correlated with core utilization, package residency, thermal throttling, and frequency transition data.

## Risks

Most entries are marked `Experimental`, so users should validate availability and behavior on target systems. Residency and occupancy events can be misread if users treat raw cycle counts as percentages without normalizing against PCU clockticks and package scope.

PROCHOT events distinguish internal and external sources; aggregating them without preserving that distinction can hide whether throttling originates on-die or from off-die sensors.

## Test/Build Signals

The file is valid JSON and contains 11 descriptors for `PCU`, each with a `PublicDescription`. Build signals are successful pmu-events conversion and perf table compilation. Runtime signals include `perf list` showing `UNC_P_*` events and `perf stat` accepting `UNC_P_CLOCKTICKS` plus at least one residency, occupancy, and throttling event on Granite Rapids hardware.
