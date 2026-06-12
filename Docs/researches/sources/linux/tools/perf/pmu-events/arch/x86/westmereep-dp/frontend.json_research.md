# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-dp/frontend.json

## Purpose

This file defines three Westmere-EP DP frontend decode events. They count decoded macro instructions, decoded macro-fused instructions, and decoded two-uop instructions.

## Important APIs/Data Structures

The file is a JSON array of event objects with `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and `UMask`. The events are `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`.

## Control Flow

There is no executable flow. A perf event-table consumer reads the three array entries and maps each symbolic event name to its raw event code/umask pair.

## Dependencies

All entries depend on Westmere-EP DP frontend PMU encodings and are available on generic counters `0,1,2,3`. The file has no `PEBS`, `MSRIndex`, `CounterMask`, edge-detect, or invert modifiers.

## Integration Points

These events integrate with perf's named event lookup for frontend analysis. They complement the broader pipeline file, which contains decode stalls and instruction queue events, by focusing on decoded instruction forms.

## Risks

The small size makes missing or malformed entries easy to overlook in broad generated tables. Because all events have similar descriptions and counter sets, validation should check event names and codes rather than only schema shape.

## Test/Build Signals

Signals include successful JSON parsing, exactly three events, and all entries having `SampleAfterValue` of `2000000`. Perf list/build output should retain the decode-oriented event names without requiring special MSR or PEBS handling.
