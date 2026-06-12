# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/counter.json

## Purpose

This file defines the available Ice Lake PMU counter inventory for Linux `perf`'s event database. It is a compact JSON array with three unit-level records describing counter availability for the core PMU, arbitration (`ARB`) unit, and clock (`CLOCK`) unit.

Rather than describing individual events, it tells perf tooling how many fixed and generic counters exist for each unit class.

## Important APIs/Data Structures

Each object is a counter-capability descriptor with these fields:

- `Unit`: PMU unit name. The file contains `core`, `ARB`, and `CLOCK`.
- `CountersNumFixed`: number of fixed-function counters for the unit.
- `CountersNumGeneric`: number of generic programmable counters for the unit.

The records are:

- `core`: 4 fixed counters and 8 generic counters.
- `ARB`: 0 fixed counters and 2 generic counters.
- `CLOCK`: 1 fixed counter and 0 generic counters.

This file intentionally does not use event-specific fields such as `EventName`, `EventCode`, or `UMask`.

## Control Flow

There is no executable control flow. Perf tooling consumes the file as unit metadata:

1. Parse counter capability records for the Ice Lake architecture.
2. Associate unit names with fixed and generic counter counts.
3. Use those counts when documenting, validating, or scheduling PMU events for the matching architecture and unit.

Because entries do not define events, runtime event resolution depends on neighboring Ice Lake event JSON files for actual event encodings.

## Dependencies

The file depends on perf's support for counter capability JSON records in the PMU event database. It also depends on Ice Lake hardware exposing the listed counter counts and on unit names matching the unit names used by event files and PMU drivers.

The `core` unit count is especially important because many Ice Lake event JSON files assume core generic counter availability.

## Integration Points

Integration points include:

- Perf PMU event generation scripts that read architecture-specific counter metadata.
- Scheduling or validation logic that needs counter inventory by PMU unit.
- Ice Lake event files such as cache and floating-point JSON descriptors, which define events that consume the listed core counters.
- Documentation generated from the PMU event database.

## Risks

The file is small but foundational. If counter counts are wrong, perf may overstate or understate how many events can be measured simultaneously. A mismatch in `Unit` naming would disconnect the capability record from event definitions.

Consumers must not treat this file as an event list. It has no `EventName` fields, so generic event-table code needs to distinguish counter capability records from normal event records.

## Test/Build Signals

The file parsed successfully with `jq` and contains three records. The records report `core` as 4 fixed and 8 generic counters, `ARB` as 0 fixed and 2 generic counters, and `CLOCK` as 1 fixed and 0 generic counters. Useful validation signals are successful PMU event generation and no parser assumption that every JSON object in `pmu-events` contains an `EventName`.

