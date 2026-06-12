# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/counter.json

## Purpose

This JSON file defines Snow Ridge PMU counter inventory. It lists the available fixed and generic counter counts for core and uncore PMU units so perf tooling can understand scheduling capacity for this architecture.

Unlike event catalogs, this file does not define individual event names or encodings. It describes how many counters are available on each PMU unit.

## Important APIs/Data Structures

The file is a JSON array of nine objects. Each object has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.

The declared units are `core`, `CHA`, `IIO`, `IRP`, `iMC`, `M2M`, `M2PCIe`, `PCU`, and `UBOX`. The `core` unit declares `3` fixed counters and `4` generic counters. Most uncore units declare no fixed counters and either two or four generic counters. The `iMC` unit declares one fixed counter and four generic counters, while `UBOX` declares one fixed counter and two generic counters.

## Control Flow

There is no executable control flow. Perf's PMU event generation reads this capacity metadata and uses it to constrain event scheduling and unit descriptions for Snow Ridge.

At runtime, this metadata informs whether a selected set of events can fit on the available counters for a unit. It does not by itself program event selectors, masks, or MSR filters.

## Dependencies

The records depend on Snow Ridge PMU unit naming and hardware counter counts. They also depend on perf's convention that core events without a `Unit` field are associated with the core PMU, while uncore event files can specify units such as `iMC`, `PCU`, or `CHA`.

The file is conceptually connected to all Snow Ridge event catalogs because those catalogs list counters or units that must be schedulable within these capacities.

## Integration Points

This file integrates with pmu-events generation and event scheduling. It provides context for `cache.json`, `floating-point.json`, and `frontend.json`, where core events list counters `0,1,2,3`.

It also establishes uncore unit capacity for other Snow Ridge catalogs that target memory controllers, CHA, I/O, PCU, M2M, M2PCIe, IRP, or UBOX units.

## Risks

Numeric values are mostly strings, but `UBOX` uses a numeric `CountersNumFixed` value. Consumers should tolerate mixed JSON scalar types instead of assuming all counter counts are strings.

Counter inventory is architecture-specific. Reusing these counts for a different x86 model would lead to wrong scheduling assumptions, especially for uncore units where fixed-counter support differs.

## Test/Build Signals

The file parsed as a JSON array with nine records. The unique units are `CHA`, `IIO`, `IRP`, `M2M`, `M2PCIe`, `PCU`, `UBOX`, `core`, and `iMC`.

Build validation should confirm pmu-events tooling accepts the mixed numeric/string scalar forms and that generated Snow Ridge PMU metadata reflects four generic core counters, three fixed core counters, and the declared uncore capacities.
