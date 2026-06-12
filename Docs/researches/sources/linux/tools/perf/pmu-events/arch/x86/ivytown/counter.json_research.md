# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/counter.json

## Purpose

This file declares Ivytown PMU counter inventory by unit. It tells perf how many fixed and generic counters exist for the core and uncore units such as CBOX, HA, iMC, IRP, PCU, QPI, R2PCIe, R3QPI, and UBOX.

## Important APIs/Data Structures

The file is a JSON array of capability objects rather than event descriptors. Each object has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. The `core` entry declares three fixed counters and four generic counters. Most uncore units declare zero fixed counters and two to four generic counters, with `IRP` and `UBOX` at two and `R3QPI` at three.

## Control Flow

Perf's pmu-events tooling reads this metadata as part of model table generation. Runtime event scheduling uses the counter inventory to understand how many events can be programmed for a PMU unit before multiplexing or rejection becomes necessary.

## Dependencies

The file depends on Ivytown hardware PMU topology and the Linux perf schema for counter metadata. It must stay consistent with event files that reference matching `Unit` names and with kernel PMU drivers that expose those units.

## Integration Points

This metadata integrates with generated perf PMU maps, event scheduling, and uncore event availability. It supports all Ivytown event categories because counter capacity affects whether groups of events can be measured together on the same PMU unit.

## Risks

Incorrect counter counts can cause perf to accept impossible event groups, reject valid groups, or multiplex unexpectedly. Unit-name drift between this file, uncore event files, and kernel PMU names would break scheduling or alias matching. Because the file has no `EventName` fields, tooling must treat it as capability metadata rather than an event list.

## Test/Build Signals

Signals include JSON validity, successful pmu-events generation without assuming event descriptor keys, correct counter counts in generated tables, and practical `perf stat` event-group behavior that matches Ivytown core and uncore counter capacity.
