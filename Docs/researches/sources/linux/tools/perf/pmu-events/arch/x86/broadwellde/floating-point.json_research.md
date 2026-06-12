# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/floating-point.json

## Purpose

`floating-point.json` defines Broadwell-DE PMU events for floating-point arithmetic, floating-point assists, move elimination, AVX/SSE transition assists, and cancelled uop dispatches. Perf uses it to expose vector/scalar floating-point instruction counts and to support derived FLOP, FP utilization, and assist metrics.

## Important APIs and Data Structures

- The file is a JSON array of 22 event objects.
- Standard fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- Important event families are `FP_ARITH_INST_RETIRED`, `FP_ASSIST`, `MOVE_ELIMINATION`, `OTHER_ASSISTS`, and `UOP_DISPATCHES_CANCELLED`.
- `FP_ARITH_INST_RETIRED` subevents split scalar, packed, single-precision, double-precision, 128-bit, and 256-bit computational instructions. Several descriptions document how packed operations and fused operations translate from retired instructions into operation counts.
- Assist events identify expensive conditions such as x87/SIMD assists and AVX-to-SSE or SSE-to-AVX transitions.

## Control Flow

Perf treats this file as a declarative event table. Build-time generation turns the JSON records into lookup entries. At runtime, direct event requests program the specified event select and umask, while metrics in `bdwde-metrics.json` combine the events into higher-level calculations such as `tma_fp_arith`, scalar/vector split, AVX width mix, and system GFLOPS.

The conceptual flow is from retired FP arithmetic subevents to derived throughput metrics, and from assist/transition events to diagnostics for pipeline disruption or instruction-mix issues. Some descriptions require MXCSR DAZ and FTZ context for accurate use, so the measured workload state affects interpretation.

## Dependencies

The definitions depend on Broadwell-DE PMU encodings and perf's event parser. Derived metrics depend on stable `EventName` values, particularly the `FP_ARITH_INST_RETIRED.*` names. Accurate interpretation also depends on instruction-set behavior, vector width, fused-operation semantics, and the workload's MXCSR flags.

## Integration Points

These events integrate with `perf list`, `perf stat -e`, FP-focused TMA metrics, HPC metrics, and instruction mix summaries. They also complement pipeline events such as uop execution and port utilization, because FP-heavy workloads often need both retired arithmetic counts and execution-resource pressure to explain bottlenecks.

## Risks

The main risk is semantic misinterpretation: some event counts represent instructions, some descriptions translate counts to operations, and fused or packed operations can count differently than a simple retired-instruction total. Assist events may be rare but severe, so sampling period and workload duration matter. Errata on AVX/SSE transition assists can affect confidence, and missing DAZ/FTZ assumptions can skew comparisons across workloads.

## Test and Build Signals

Build validation is successful JSON parsing and PMU table generation. Runtime signals include `perf list` exposing the FP events, direct measurements for representative scalar and packed events, and plausible `perf stat -M` results for FP arithmetic and GFLOPS metrics on known scalar, SSE, and AVX workloads. Assist events should remain near zero on clean vector code and rise on workloads intentionally triggering FP assists or AVX/SSE transitions.
