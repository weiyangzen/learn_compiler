# Research: sources/linux/tools/perf/pmu-events/arch/x86/silvermont/counter.json

## Purpose

This JSON file defines the Silvermont core PMU counter topology for perf's event-table data. It contains a single object stating that the `core` unit has four fixed counters and two generic programmable counters.

## Important APIs/Data Structures

The file is a JSON array with one dictionary. Its fields are `Unit: "core"`, `CountersNumFixed: "4"`, and `CountersNumGeneric: "2"`.

Unlike event category files, this file has no `EventName`, `EventCode`, `UMask`, or descriptions. It describes available counter resources rather than a measurable hardware event.

## Control Flow

There is no executable control flow. Perf tooling reads this metadata when building or using the Silvermont PMU event catalog. The values inform scheduling and presentation of fixed versus generic counter capacity for the core PMU.

## Dependencies

The metadata depends on Silvermont hardware exposing four fixed-function counters and two generic counters. It also depends on perf understanding the `counter.json` schema and associating `Unit: "core"` with the Silvermont architecture directory.

## Integration Points

This file integrates with the other Silvermont event files by defining the counter capacity those events must fit into. Most Silvermont event aliases in the category JSON files list `Counter: "0,1"`, matching the two generic counters declared here.

## Risks

If the generic or fixed counter counts are wrong, perf may present or schedule invalid event combinations. Because the file has only one object and no event aliases, schema mistakes are easy to miss unless counter metadata is explicitly validated.

## Test/Build Signals

The file parses as valid JSON and contains one entry. Build checks should verify the entry remains `Unit: "core"` with `CountersNumFixed` equal to `4` and `CountersNumGeneric` equal to `2`. Runtime confidence comes from Silvermont perf scheduling behavior matching two generic core events plus the supported fixed-counter events.
