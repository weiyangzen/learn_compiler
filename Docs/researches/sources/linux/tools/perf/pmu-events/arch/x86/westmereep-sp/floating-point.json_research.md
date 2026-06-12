# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-sp/floating-point.json

## Purpose

This file defines 28 Westmere-EP SP floating-point and SIMD PMU events. The table covers x87 assists, x87/MMX/SSE computational uops, FP/MMX transitions, and SIMD integer operation classes.

## Important APIs/Data Structures

The file is a JSON array with standard event fields: `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and `UMask`; `PEBS` appears on the three `FP_ASSIST.*` events. Families include `FP_ASSIST`, `FP_COMP_OPS_EXE`, `FP_MMX_TRANS`, `SIMD_INT_128`, and `SIMD_INT_64`.

## Control Flow

There is no local control flow. Perf-style consumers iterate the array and map each event name to the encoded event selector fields, using `PEBS` for precise assist events.

## Dependencies

All events depend on Westmere-EP SP core PMU encodings. They are available on generic counters `0,1,2,3`; operation classes share event codes with distinct `UMask` values, so the masks are part of the essential identity.

## Integration Points

The file integrates with named event lookup for SP floating-point and SIMD profiling. It aligns with the SP pipeline table, which separately covers retired SSE uops and broader uop flow.

## Risks

Shared event codes across many SIMD subevents make mask accuracy critical. The assist entries have lower sample periods and PEBS markers, so losing those optional fields would alter profiling behavior even if the event name remains visible.

## Test/Build Signals

Validation should confirm 28 entries and PEBS on `FP_ASSIST.ALL`, `FP_ASSIST.INPUT`, and `FP_ASSIST.OUTPUT`. Generated perf output should expose representative names from all five families.
