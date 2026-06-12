# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemep/floating-point.json

## Purpose

This file defines Nehalem EP floating-point, MMX, SSE, and SIMD integer PMU events for perf. It provides aliases for floating-point assists, executed FP/SSE operation classes, MMX-to-FP transition events, and 64-bit or 128-bit SIMD integer operation categories.

The file contains 28 event records.

## Important APIs/Data Structures

The JSON event records use these fields:

- `EventName`: aliases in the `FP_ASSIST`, `FP_COMP_OPS_EXE`, `FP_MMX_TRANS`, `SIMD_INT_128`, and `SIMD_INT_64` families.
- `EventCode` and `UMask`: PMU encoding for the operation or assist category.
- `Counter`: eligible generic counters.
- `PEBS`: present on supported precise-sampling events.
- `SampleAfterValue`: default sample period.
- `BriefDescription`: user-facing event explanation.

The operation classes distinguish x87, MMX, SSE floating-point, SSE integer, packed/scalar, single/double precision, and SIMD integer pack/unpack/shift/logical/arithmetic/multiply/shuffle categories.

## Control Flow

The file is declarative. Perf's pmu-events generator reads the array and creates Nehalem EP event entries. At runtime, users select aliases through `perf stat` or `perf record`; perf maps them to event selectors and, where applicable, enables PEBS handling.

## Dependencies

The definitions depend on the Nehalem EP core PMU, perf's JSON event schema, and counter metadata for the four generic counters. PEBS entries depend on hardware and kernel support for precise event-based sampling.

## Integration Points

The file integrates with `perf list` for FP/SIMD aliases, `perf stat` for operation mix and assist counts, and `perf record` for precise sampling when PEBS is available. It can support compiler and numeric-code investigations by exposing FP assist costs, vectorization mix, and legacy MMX transition behavior.

## Risks

Operation-class names are architecture-specific and should not be generalized to newer SIMD widths. PEBS support is event-specific, so tools must not infer precise sampling from the category alone. Floating-point assist events can be rare and sensitive to workload, so low counts may require adjusted sampling periods or longer runs.

## Test/Build Signals

Signals include JSON parse success, generated perf aliases for all five event families, and `perf list` showing the FP/SIMD names on Nehalem EP. Runtime smoke tests should use representative aliases such as `FP_ASSIST.ALL`, `FP_COMP_OPS_EXE.SSE_FP`, and `SIMD_INT_128.PACKED_ARITH`; PEBS tests should be limited to entries that explicitly carry `PEBS`.
