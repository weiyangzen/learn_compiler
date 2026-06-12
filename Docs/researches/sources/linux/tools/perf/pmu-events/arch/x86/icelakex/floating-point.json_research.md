# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/floating-point.json

## Purpose

`floating-point.json` defines Ice Lake Xeon core PMU events for floating-point assists and retired floating-point arithmetic instructions. It lets perf expose scalar, vector-width, and operation-density views of FP work so users can distinguish microcode assists from actual retired FP arithmetic throughput.

## Important APIs and Data Structures

- The file is a JSON array of 13 event objects.
- Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription` where present, and `SampleAfterValue`.
- `ASSISTS.FP` uses event code `0xc1` and counts microcode floating-point assists.
- The `FP_ARITH_INST_RETIRED.*` family uses event code `0xc7` with different umasks for scalar, 128-bit, 256-bit, 512-bit, packed single, packed double, vector, 4-FLOP, and 8-FLOP classes.
- All events in this file are available on programmable core counters `0,1,2,3,4,5,6,7`.
- Several entries are aggregate views, such as `FP_ARITH_INST_RETIRED.SCALAR`, `FP_ARITH_INST_RETIRED.VECTOR`, `FP_ARITH_INST_RETIRED.4_FLOPS`, and `FP_ARITH_INST_RETIRED.8_FLOPS`.

## Control Flow

This file is a declarative perf event table. During build, perf converts the JSON objects into Ice Lake Xeon PMU event records. At runtime, a request for an event such as `FP_ARITH_INST_RETIRED.512B_PACKED_DOUBLE` resolves to its raw encoding and counter constraints, then the core PMU counts matching retired FP arithmetic instructions.

The conceptual flow separates exceptional FP execution from regular FP retirement. `ASSISTS.FP` highlights operations that required microcode help, while the retired-arithmetic family classifies normal FP instructions by scalar/vector shape and data width. Aggregate masks let users ask broad questions first, then narrow to scalar single/double or packed 128/256/512-bit classes.

## Dependencies

The definitions depend on Ice Lake Xeon PMU encodings and perf's standard PMU JSON schema. They depend on the `core` counter capacity from `icelakex/counter.json`, which declares 8 generic counters matching the counter availability listed here. Derived metrics for FP utilization or vectorization depend on these exact event names and their aggregate-mask semantics.

## Integration Points

These events appear in `perf list` and are directly usable through `perf stat -e` for floating-point workload characterization. They integrate with pipeline, top-down, and HPC-oriented analyses by showing whether a workload retires scalar FP, narrow vectors, AVX-512-width vectors, or experiences FP assists. They can also be combined with instruction, cycle, and frequency events to estimate FP intensity and vectorization quality.

## Risks

The aggregate umasks must be interpreted carefully: `SCALAR`, `VECTOR`, `4_FLOPS`, and `8_FLOPS` are event classifications, not necessarily complete FLOP accounting by themselves. Instruction counts and operation counts can differ, especially for fused operations, packed widths, and masked vector execution. `ASSISTS.FP` is a microcode-assist signal and should not be mixed with retired arithmetic counts as if it were another FP instruction class. Any metric relying on exact vector-width splits will be sensitive to umask mistakes or future event renames.

## Test and Build Signals

Build signals include valid JSON and successful perf PMU event generation. Runtime checks should verify that `perf list` includes `ASSISTS.FP` and the `FP_ARITH_INST_RETIRED.*` family on Ice Lake Xeon. Representative `perf stat -e` tests can use scalar FP loops, AVX2 loops, and AVX-512 loops to confirm that scalar, 256-bit, and 512-bit entries move in distinct ways. A workload known to trigger floating-point assists can be used to validate `ASSISTS.FP`.
