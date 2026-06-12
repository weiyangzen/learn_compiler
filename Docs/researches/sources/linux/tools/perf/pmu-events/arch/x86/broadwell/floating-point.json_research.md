# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/floating-point.json

## Purpose

This JSON file defines 22 Broadwell floating-point, SIMD, move-elimination, AVX/SSE transition, and SIMD dispatch-cancellation PMU events for perf. Its main role is to make Broadwell FP arithmetic throughput, precision mix, vector width mix, FP assists, and SIMD execution issues observable through named events and through derived metrics.

## Important APIs/Data Structures

The top-level structure is a JSON array of event records. Common fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`, `CounterMask`, and `Errata`.

The largest event family is `FP_ARITH_INST_RETIRED.*`, with 12 entries using `EventCode` `0xc7` and different `UMask` combinations to classify scalar, packed, single precision, double precision, 128-bit vector, 256-bit vector, and aggregate vector arithmetic. The file also defines `FP_ASSIST.*` events for SIMD and x87 assists, `MOVE_ELIMINATION.SIMD_*`, `OTHER_ASSISTS.AVX_TO_SSE`, `OTHER_ASSISTS.SSE_TO_AVX`, and `UOP_DISPATCHES_CANCELLED.SIMD_PRF`.

## Control Flow

There is no executable control flow. Perf reads the event records, exposes the names to users, and programs Broadwell counters according to the selector and mask fields.

The practical analysis flow is hierarchical. Users can first count broad events such as `FP_ARITH_INST_RETIRED.VECTOR` or `FP_ASSIST.ANY`, then refine the result through width and precision events such as `FP_ARITH_INST_RETIRED.128B_PACKED_SINGLE`, `FP_ARITH_INST_RETIRED.256B_PACKED_DOUBLE`, or scalar single/double variants. Assist and transition events provide follow-up evidence when floating-point code suffers from denormal, x87, or AVX/SSE mixing penalties.

## Dependencies

The file depends on Broadwell PMU semantics for event codes `0xc7`, `0xCA`, `0x58`, `0xC1`, and `0xA0`. All listed events use generic core counters `0,1,2,3`, so they depend on the core counter capacity declared in `counter.json`.

Several derived metrics in `bdw-metrics.json` depend on these event names. Examples include `tma_fp_scalar`, `tma_fp_vector`, `tma_fp_vector_128b`, `tma_fp_vector_256b`, `tma_fp_arith`, `tma_x87_use`, and instruction-mix metrics such as `tma_info_inst_mix_ipflop` and `tma_info_core_flopc`.

## Integration Points

Perf integrates these definitions into event listing, counting, and metric formulas. Users can request raw event names directly with perf stat, while metric users consume them indirectly through top-down and instruction-mix formulas.

The file is especially tied to compiler and numerical-code analysis. The FP arithmetic retired events expose whether generated code is scalar or vectorized and whether it uses 128-bit or 256-bit vectors. Assist and transition events integrate with diagnosis of MXCSR settings, denormals, legacy SSE and AVX mixing, x87 usage, and SIMD physical register file pressure.

## Risks

Several descriptions note that some instructions count twice because they perform multiple calculations per element. That makes these events useful for operation-rate estimates but risky if interpreted as a simple instruction count.

The public descriptions repeatedly mention DAZ and FTZ MXCSR requirements for using FP arithmetic events. If denormal handling state differs from expectations, counts and assist behavior may be misleading. `OTHER_ASSISTS.AVX_TO_SSE` and `OTHER_ASSISTS.SSE_TO_AVX` carry erratum `BDM30`, so these transition counts need hardware-errata awareness.

Aggregate masks such as `FP_ARITH_INST_RETIRED.4_FLOPS`, `PACKED`, `SINGLE`, `DOUBLE`, and `VECTOR` can overlap conceptually with narrower events. Analysis code must avoid summing overlapping categories as though they were disjoint unless the masks are explicitly intended for that formula.

## Test/Build Signals

Basic validation is that the file parses as a JSON array with 22 event objects and that each object has `EventName`, `EventCode`, and `UMask`. Build validation should confirm that perf's generated Broadwell event tables include the FP event names.

Runtime checks should include `perf list` visibility for `FP_ARITH_INST_RETIRED.*`, `FP_ASSIST.*`, and `OTHER_ASSISTS.*`, plus simple `perf stat` runs over scalar and vector floating-point workloads. Metric-level validation should verify that Broadwell metrics referencing `FP_ARITH_INST_RETIRED.SCALAR`, `.VECTOR`, `.128B_PACKED_*`, and `.256B_PACKED_*` resolve without missing-symbol errors.
