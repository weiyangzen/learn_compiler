# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmontplus/counter.json

## Purpose
This JSON array defines Goldmont Plus counter inventory metadata. It declares the number of available counters for the `core` PMU unit rather than naming individual events.

## Important APIs/Data Structures
The single object uses `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. For `core`, the file declares `3` fixed counters and `4` generic counters.

## Control Flow
There is no event programming flow in this file. A consumer reads the unit inventory first, then uses it to validate whether events in category files can fit on the target PMU.

## Dependencies
The metadata depends on the Goldmont Plus core PMU shape. It does not contain event encodings, masks, sample periods, PEBS flags, or metric formulas.

## Integration Points
This file integrates with the surrounding Goldmont Plus event files by giving their `Counter` fields a capacity context. Events listing `0,1,2,3` align with the four generic counters declared here, while fixed-counter events in pipeline data align with the three fixed counters.

## Risks
The values are strings, not consistently numeric types, so consumers should parse or compare them carefully. Treating this as an event table would fail because it lacks `EventName`, `EventCode`, and `UMask`.

## Test/Build Signals
The file parsed as a JSON array with 1 record. The only declared unit is `core`, with `CountersNumFixed` equal to `3` and `CountersNumGeneric` equal to `4`.
