# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/floating-point.json

## Purpose

This file defines Sandy Bridge floating-point and SIMD performance events. Its 15 records cover floating-point assists, SSE scalar and packed operations, x87 operations, AVX/SSE transition assists, AVX store assists, and 256-bit SIMD floating-point execution.

## Important APIs and Data Structures

Each record is a core PMU event object with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `SampleAfterValue`, and usually `Counter`. Some assist events use `CounterMask` to count cycles or occurrences under a threshold condition. The main families are `FP_ASSIST`, `FP_COMP_OPS_EXE`, `OTHER_ASSISTS`, and `SIMD_FP_256`.

The event names are important inputs for top-down and HPC-style derived metrics. `FP_COMP_OPS_EXE.SSE_*` and `SIMD_FP_256.PACKED_*` are referenced by metrics such as `tma_fp_scalar`, `tma_fp_vector`, `tma_fp_vector_128b`, and `tma_fp_vector_256b` in `snb-metrics.json`.

## Control Flow

The file is declarative. Perf tooling reads the array, converts each event object into an alias with raw selector fields, and makes those aliases available for direct counting and for metric expression evaluation. Derived metrics then combine these events with uop-dispatch events from `pipeline.json`.

## Dependencies

The file depends on the Sandy Bridge core counter model in `counter.json`. It also depends on event names in `pipeline.json` for derived ratios, especially `UOPS_DISPATCHED.THREAD`. The metrics in `snb-metrics.json` depend on these floating-point aliases remaining stable and count-domain-compatible.

## Integration Points

These events integrate into `Compute`, `Flops`, `HPC`, and top-down metric groups through `snb-metrics.json` and `metricgroups.json`. They are also directly useful as perf event aliases for identifying scalar/vector FP mix, x87 use, and performance costs from assists or AVX/SSE state transitions.

## Risks

Floating-point metrics can overcount relative to retired instructions because they operate in uop/count domains and some operations may be counted differently by width or instruction form. The metric file itself notes possible overcounting for FP arithmetic, so changing these event names or selector values can have wider effects than direct alias breakage. Assist events may also be sparse, so sampling periods and counter masks should be kept intentional.

## Test and Build Signals

The file should parse as valid JSON with 15 event objects. Validation should confirm all events have `EventName`, `EventCode`, `UMask`, and descriptions, and that `snb-metrics.json` references to `FP_COMP_OPS_EXE.*` and `SIMD_FP_256.*` resolve exactly. A practical build signal is successful PMU event table generation without unresolved metric expression symbols.
