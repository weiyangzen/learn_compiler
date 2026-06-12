# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/counter.json

## Purpose

This file declares the fixed and generic counter inventory for JakeTown PMU units. It gives perf metadata about how many counters are available for the core PMU and each uncore unit so event scheduling can account for hardware limits.

## Important APIs/data structures

The file is a JSON array of 10 unit-capacity descriptors. Each object has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.

The listed units are `core`, `CBOX`, `PCU`, `UBOX`, `QPI`, `R3QPI`, `R2PCIe`, `HA`, `iMC`, and `IRP`. The core PMU has 3 fixed counters and 4 generic counters. Most uncore units have 0 fixed counters and 4 generic counters, while `UBOX` and `IRP` have 2 generic counters and `R3QPI` has 3 generic counters.

## Control flow

The source is declarative. Perf's PMU event tooling reads it as scheduling metadata rather than as event definitions. When a user groups events, the counter inventory constrains whether the requested event set can fit on each PMU unit.

## Dependencies

This file depends on the same architecture-specific PMU table infrastructure as event JSON files, but its schema is different: it has no `EventName`, event code, unit mask, or description fields. It depends on JakeTown hardware exposing the named PMU units with the listed counter counts.

## Integration points

The counter inventory integrates with event files for JakeTown core and uncore units. For example, `cache.json`, `floating-point.json`, and `frontend.json` entries that list `Counter: "0,1,2,3"` line up with the core PMU's 4 generic counters; uncore files for units such as `R2PCIe`, `iMC`, and `PCU` rely on the uncore capacities listed here.

## Risks

Because this file contains capacity metadata rather than events, tools that assume every JSON object has `EventName` would fail or misreport it. Incorrect counter counts can cause either false scheduling failures or impossible event groups that only fail at runtime.

The unit names must exactly match the names used by event files and perf's PMU naming logic. A mismatch would break the connection between event descriptors and the available counter inventory.

## Test/build signals

Validation should confirm that the JSON parses to 10 entries and each entry has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. Perf build checks should treat it as counter metadata, not raw event metadata. Runtime signals are indirect: grouped events should respect the declared limits, and perf should report counter scheduling conflicts consistently when too many events target a constrained unit such as `UBOX` or `IRP`.
