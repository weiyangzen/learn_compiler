# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/uncore-power.json

## Purpose

This JSON file defines Sierra Forest package-control-unit uncore PMU aliases for perf. It contains 11 package-scoped `PCU` events for PCU clockticks, frequency limit cycles, frequency transition cycles, package C-state residency, core C-state occupancy, and internal or external PROCHOT assertion cycles.

## Important APIs/Data Structures

The file is a JSON array of event objects. Every entry includes `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, and `Unit`; most entries are marked `Experimental`.

All events use `Unit: "PCU"`, `PerPkg: "1"`, and counters `0,1,2,3`. The event names are single-purpose aliases: `UNC_P_CLOCKTICKS`, thermal and power frequency-limit cycle counters, `UNC_P_FREQ_TRANS_CYCLES`, `UNC_P_PKG_RESIDENCY_C2E_CYCLES`, `UNC_P_PKG_RESIDENCY_C6_CYCLES`, `UNC_P_POWER_STATE_OCCUPANCY_CORES_C0`, `C3`, `C6`, and PROCHOT cycle counters.

## Control Flow

There is no executable control flow. Perf parses the event objects and exposes each `EventName` as a PCU PMU alias. Runtime selection of an alias programs the PCU event code on an available package-scoped counter.

The file's semantics are simpler than the larger uncore tables because the event names do not use `UMask`-driven subevents. The event code alone identifies the package power, residency, occupancy, or throttling signal.

## Dependencies

The table depends on Sierra Forest exposing a `PCU` uncore PMU with four counters and package-level visibility. It also depends on perf support for the common event-table fields used here and for public descriptions that explain unit-specific behavior such as fixed 1 GHz PCU clockticks.

## Integration Points

These aliases integrate with perf as package power-management signals. They are useful alongside core pipeline counters when frequency transitions or thermal and power limits explain throughput changes. They also complement memory-controller powerdown and throttle events by distinguishing package-level power control from memory-subsystem power behavior.

## Risks

Eight entries are marked `Experimental`. Occupancy events report counts tied to package-level C-state conditions rather than per-thread execution, so they require careful normalization against elapsed PCU clockticks. Residency events exclude transition times according to their descriptions, which matters when deriving percentages or entrance rates.

## Test/Build Signals

The file parses as valid JSON and contains 11 entries. Build validation should verify all entries use `Unit: "PCU"` and `PerPkg: "1"`. Runtime smoke tests should check `perf list` visibility for `UNC_P_CLOCKTICKS`, `UNC_P_FREQ_MAX_POWER_CYCLES`, `UNC_P_FREQ_TRANS_CYCLES`, `UNC_P_POWER_STATE_OCCUPANCY_CORES_C0`, and the PROCHOT cycle aliases on supported Sierra Forest hardware.
