# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-sp/counter.json

## Purpose

This file defines the counter inventory metadata for the Westmere-EP SP core PMU. It states the number of available fixed and generic counters rather than individual event encodings.

## Important APIs/Data Structures

The file is a JSON array containing one object: `Unit` is `core`, `CountersNumFixed` is `4`, and `CountersNumGeneric` is `4`. Unlike event category files, it has no `EventName`, `EventCode`, `UMask`, or sample-period fields.

## Control Flow

There is no executable flow. A consumer reads the single metadata object and uses it to understand counter capacity for the core PMU.

## Dependencies

The data depends on Westmere-EP SP hardware counter topology. It should be interpreted alongside the event files whose entries often specify allowed generic counter lists such as `0,1,2,3`.

## Integration Points

Perf table generation and scheduling logic can use this metadata when presenting or constraining event groups for the SP core PMU. It provides the capacity context for all SP event categories in the same directory.

## Risks

Because the schema differs from normal event files, validators that require `EventName` or `EventCode` on every PMU JSON object would falsely reject this file. Conversely, treating it as an event would create an invalid named event.

## Test/Build Signals

Validation should confirm exactly one object, `Unit: core`, four fixed counters, and four generic counters. Build logic should accept the metadata-only schema without producing a perf event name from it.
