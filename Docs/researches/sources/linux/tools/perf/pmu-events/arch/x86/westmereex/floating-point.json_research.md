# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereex/floating-point.json

## Purpose

This file defines Westmere-EX PMU event aliases for floating-point, MMX, SSE, and SIMD integer execution behavior. It contains 28 records covering x87 assists, floating-point computational operations, FP/MMX transition costs, SIMD integer packed operations, and retired SSE-style uops.

## Important APIs/Data Structures

The file is a JSON array of event records using the pmu-events schema. Key fields are:

- `EventName`: aliases such as `FP_ASSIST.ALL`, `FP_COMP_OPS_EXE.SSE_DOUBLE_PRECISION`, `FP_MMX_TRANS.TO_MMX`, `SIMD_INT_128.PACKED_MPY`, and `SSEX_UOPS_RETIRED.SCALAR_SINGLE`.
- `EventCode` and `UMask`: raw hardware selectors, with families sharing an event code and varying the mask.
- `Counter`: allowed generic counter list, generally `0,1,2,3`.
- `PEBS`: set on the `FP_ASSIST.*` records, marking precise-event support.
- `SampleAfterValue`: default sampling period hints.
- `BriefDescription`: human-readable perf descriptions.

## Control Flow

The file has no executable control flow. Its implicit structure groups related aliases: FP assists, FP computational operations, transition events, 64-bit and 128-bit SIMD integer operations, and precise retired SSE uop categories.

## Dependencies

The records depend on Westmere-EX PMU definitions for floating-point and SIMD event encoding. PEBS-marked assists depend on perf and kernel support for precise sampling. The schema depends on the shared pmu-events generator's JSON parser and field-name conventions.

## Integration Points

The aliases are integrated into perf's generated event tables for the Westmere-EX model. They are useful alongside `pipeline.json`, which also contains retired uop and instruction-retirement events, and `counter.json`, which defines the available generic counters.

## Risks

Several records describe similar subfamilies with only `UMask` differences, so mask mistakes can swap scalar, packed, single-precision, and double-precision meanings. The FP/MMX transition events are performance-diagnostic counters; if descriptions are ambiguous, users may misinterpret transition direction. PEBS annotations must stay accurate because precise sampling capability affects accepted perf modifiers and profiling quality.

## Test/Build Signals

The minimum build signal is successful JSON parsing and pmu-events table generation. Focused checks should verify unique `EventName` values, required fields on every object, valid `PEBS` encoding where present, and alias lookup through perf for representative events such as `FP_ASSIST.ALL` and `SIMD_INT_128.PACKED_MPY`.
