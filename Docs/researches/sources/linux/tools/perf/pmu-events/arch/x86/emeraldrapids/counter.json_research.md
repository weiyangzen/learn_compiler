# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/counter.json

## Purpose

This JSON file declares the PMU counter inventory for Emerald Rapids core and uncore units. It tells perf how many fixed and generic counters are available for each PMU unit, allowing event scheduling and uncore PMU handling to reflect the server platform's hardware.

The file contains 16 unit records.

## Important APIs/Data Structures

The top-level structure is a JSON array of counter-capacity objects. Each object uses `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.

The `core` unit declares four fixed counters and eight generic counters. Additional units include `PCU`, `IRP`, `M2PCIe`, `IIO`, `iMC`, `M2M`, `M3UPI`, `UPI`, `CHA`, `CXLCM`, `CXLDP`, `MCHBM`, `M2HBM`, `UBOX`, and `MDF`, with generic counter counts ranging from two to eight and zero fixed counters for those uncore units.

## Control Flow

Perf's pmu-events build process reads the array into generated model metadata. At runtime, perf uses the unit names and counts to reason about available counters for core and uncore PMUs. Core events use the `core` inventory; uncore events in other Emerald Rapids category files use their corresponding unit inventories.

There is no procedural control flow in the file. The runtime effect is capacity lookup by PMU unit name.

## Dependencies

This file depends on perf's support for counter metadata files and on Emerald Rapids hardware definitions for core and uncore PMU units. It must remain consistent with event files that assign events to unit-specific PMUs, including core cache events and any uncore JSON files for PCU, IIO, memory controllers, UPI, CHA, CXL, HBM, UBOX, and MDF.

It also depends on perf's x86 uncore PMU naming conventions matching the `Unit` strings used here.

## Integration Points

The `core` entry integrates with core event files such as `cache.json`. The uncore entries integrate with server platform monitoring, memory-controller bandwidth analysis, fabric and interconnect events, CXL monitoring, HBM-related events, and box-level PMUs.

The metadata affects event grouping and multiplexing decisions. It also influences whether perf can schedule multiple events simultaneously on a given PMU unit without rotating them.

## Risks

Wrong counter counts can cause perf to accept impossible groups, reject valid groups, or multiplex unnecessarily. Unit-name mismatches are another significant risk because uncore PMUs are discovered and addressed by unit naming conventions.

Emerald Rapids has many PMU units; copying counter inventories from a nearby server generation without checking unit availability could silently degrade event scheduling or omit platform-specific PMUs such as CXL or HBM units.

## Test/Build Signals

The file should parse as a 16-record JSON array. Build validation is successful pmu-events generation with all unit names recognized by the tooling. Runtime validation on Emerald Rapids hardware includes checking that `perf list` exposes expected core and uncore PMUs and that event groups schedule according to eight generic core counters, four fixed core counters, and the declared uncore capacities.
