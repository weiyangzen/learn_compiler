# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/counter.json

## Purpose

`counter.json` describes Haswell Xeon PMU counter capacity by unit. It tells perf how many fixed and generic counters are available for the core PMU and for uncore units such as CBox, HA, IRP, PCU, QPI, R2PCIe, R3QPI, SBOX, UBOX, and integrated memory controller.

## Important APIs/Data Structures

The file is a JSON array of unit-capacity objects. Each object has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. The `core` unit advertises three fixed counters and four generic counters. Most uncore units advertise zero fixed counters and two to four generic counters depending on the PMU block.

## Control Flow

There is no executable control flow. Perf's pmu-events tooling reads the array and associates counter counts with the corresponding PMU units. Runtime scheduling can use this metadata to understand how many events may be programmed for a unit before multiplexing or scheduling conflicts are likely.

## Dependencies

The data depends on Haswell Xeon PMU topology and unit naming used by sibling event JSON files. `Unit` values must match units referenced elsewhere, such as `CBOX`, `HA`, `IRP`, `PCU`, `QPI`, `R2PCIe`, `R3QPI`, `SBOX`, `UBOX`, and `iMC`.

## Integration Points

This file integrates event catalogs with counter-resource metadata. Core events rely on the `core` capacity entry, while uncore files rely on unit entries so perf can describe or reason about the available counters for package, interconnect, power, I/O, and memory-controller PMUs.

## Risks

Incorrect counter counts can cause misleading scheduling expectations, unexpected multiplexing, or failure to represent hardware limits. Unit spelling is also part of the contract; a mismatch between this file and event descriptors leaves a PMU unit without matching capacity metadata.

## Test/Build Signals

Signals include successful JSON parsing and generated PMU metadata that includes all eleven units. Validation should compare unit names referenced by Haswell Xeon event files against this counter table and check that perf scheduling behavior matches the advertised fixed and generic counter counts on matching hardware.
