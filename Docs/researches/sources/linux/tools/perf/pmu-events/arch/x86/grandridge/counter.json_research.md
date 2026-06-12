# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/counter.json

## Purpose
This JSON array defines Grand Ridge PMU unit counter inventory. It lists core and uncore-like units with their fixed and generic counter capacities.

## Important APIs/Data Structures
Each object uses `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. The `core` unit declares `3` fixed counters and `8` generic counters. Additional units `B2CMI`, `CHA`, `IMC`, `IIO`, `IRP`, `PCU`, and `CHACMS` declare no fixed counters and four generic counters each.

## Control Flow
The file is capacity metadata, not an event table. Consumers read it to decide which PMU units exist and how many counters can be scheduled for each unit.

## Dependencies
The metadata depends on Grand Ridge unit naming and counter counts. It does not include event selectors, masks, metric formulas, or sample periods.

## Integration Points
This file gives context to Grand Ridge event files that list counters `0,1,2,3,4,5,6,7` for core events. It also indicates that the Grand Ridge catalog can include non-core PMU units even though this work item's event files are mostly core-oriented.

## Risks
Most numeric values are strings, but `PCU` has `CountersNumGeneric` as a number. Consumers should tolerate mixed JSON scalar types. Treating non-core units as core counters would overstate available programmable core slots.

## Test/Build Signals
The file parsed as a JSON array with 8 records. The declared units are `core`, `B2CMI`, `CHA`, `IMC`, `IIO`, `IRP`, `PCU`, and `CHACMS`.
