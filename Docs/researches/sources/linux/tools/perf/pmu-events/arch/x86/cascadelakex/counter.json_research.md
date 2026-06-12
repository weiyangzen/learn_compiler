# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/counter.json

## Purpose

`counter.json` describes the number of fixed and generic counters available for each Cascade Lake Xeon PMU unit known to perf. It is capacity metadata, not a list of events and not executable code.

Perf uses this information when mapping event aliases and metrics onto hardware PMUs. The file helps the event scheduler understand how many counters are available for core and uncore units such as CHA, IIO, UPI, memory controllers, and power-control units.

## Important APIs/Data Structures

The top-level structure is a JSON array with 10 PMU unit records. Each record has:

- `Unit`: PMU unit name.
- `CountersNumFixed`: number of fixed-function counters for that unit.
- `CountersNumGeneric`: number of programmable generic counters for that unit.

The units and capacities are:

- `core`: 3 fixed counters and 4 generic counters.
- `CHA`: 0 fixed counters and 4 generic counters.
- `IIO`: 0 fixed counters and 4 generic counters.
- `IRP`: 0 fixed counters and 2 generic counters.
- `UPI`: 0 fixed counters and 4 generic counters.
- `M2M`: 0 fixed counters and 4 generic counters.
- `iMC`: 1 fixed counter and 4 generic counters.
- `M3UPI`: 0 fixed counters and 3 generic counters.
- `PCU`: 0 fixed counters and 4 generic counters.
- `UBOX`: 1 fixed counter and 2 generic counters.

These values are strings in the JSON source, matching the formatting used by the pmu-events metadata files.

## Control Flow

There is no control flow in the file. The effective flow is:

1. Perf's pmu-events build tooling parses the unit records.
2. Generated PMU metadata carries counter-count information for the Cascade Lake Xeon model.
3. At runtime, perf event and metric scheduling can use the unit capacities to decide whether requested events fit in one group, require multiplexing, or are unsupported for simultaneous counting.

The file acts as a shared scheduling constraint table for the raw event files and the metric formulas that reference those events.

## Dependencies

- Perf's pmu-events JSON parser and counter metadata schema.
- Cascade Lake Xeon PMU unit naming. `Unit` values must match the unit names used by event JSON files and by perf's PMU discovery layer.
- Hardware topology and driver support for the listed core and uncore units.

## Integration Points

`counter.json` integrates with all other files in the `cascadelakex` PMU directory. Event files specify counters and units for individual aliases, while metric files may require multiple events from several units. This file provides the per-unit capacity view used to reason about those combinations.

The most visible integration point is perf event grouping: if a metric expands to more events on a unit than its generic and fixed counters can handle, perf may need to split groups or multiplex counts. The core record is also tied to architectural fixed counters used by common events such as cycles and retired instructions.

## Risks

- Incorrect counter counts can cause perf to accept impossible event groups, reject valid groups, or multiplex unnecessarily.
- Unit-name drift is high impact because event files and counter records are joined by exact textual unit names.
- The string-encoded numeric fields rely on downstream parsers accepting numeric strings. A format change to bare numbers would need schema compatibility checks.
- Uncore units differ in scope and instance count, so these per-unit capacities do not by themselves describe package, die, channel, or link topology.

## Test/Build Signals

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/counter.json` should report 10 records.
- The observed key set is limited to `CountersNumFixed`, `CountersNumGeneric`, and `Unit`.
- JSON validation plus perf pmu-events generation should complete without schema errors.
- Cross-file checks should confirm that unit names used by Cascade Lake Xeon event files match one of the units listed here or another intentionally supported perf unit.
- Runtime confidence comes from `perf stat` groups that exercise core and uncore events without unexpected scheduling failures on supported Cascade Lake Xeon systems.
