# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/floating-point.json

## Purpose
This JSON array defines 13 Grand Ridge floating-point PMU events. It covers divider active cycles, retired floating-point FLOPs, retired floating-point instruction width/type variants, floating-point assists, and retired floating-point divide uops.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. `ARITH.FPDIV_ACTIVE` includes `CounterMask`. Two records, `FP_FLOPS_RETIRED.DP` and `FP_FLOPS_RETIRED.SP`, are marked `Deprecated` and described as aliases to `FP64` and `FP32`.

## Control Flow
Consumers program the selected event on generic counters `0,1,2,3,4,5,6,7`. `CounterMask` changes the semantics of the active divider event to count cycles satisfying the threshold. Deprecated aliases should resolve only for compatibility.

## Dependencies
The file depends on Grand Ridge PMU encodings `0xc2`, `0xc3`, `0xc7`, `0xc8`, and `0xcd`. It has no MSR filters, PEBS fields, or metric expressions.

## Integration Points
Floating-point operation and divider events provide inputs for throughput and arithmetic mix analysis. Grand Ridge metric formulas in `grr-metrics.json` include floating-point and arithmetic mix metrics that can be related to these event names.

## Risks
FLOP events and instruction-retired events measure different quantities. Deprecated aliases can duplicate newer event names if both are exposed as primary. `CounterMask` must be retained for divider-active cycle interpretation.

## Test/Build Signals
The file parsed as a JSON array with 13 records. All events target counters `0,1,2,3,4,5,6,7`; two are deprecated and one uses `CounterMask`.
