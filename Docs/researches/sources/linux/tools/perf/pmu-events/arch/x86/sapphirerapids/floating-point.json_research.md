# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/floating-point.json

## Purpose
This JSON file defines Sapphire Rapids PMU events for floating-point activity, floating-point assists, dispatched FP operations, and retired FP arithmetic by vector width and precision. It supports perf users and metrics that analyze scalar, vector, AVX, AVX-512, and half-precision FP behavior.

## Important APIs/data structures
The file is a JSON array of 28 event objects. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, `SampleAfterValue`, and, for active-cycle events, `CounterMask`.

The event families are `ARITH.FPDIV_ACTIVE`, `ASSISTS.FP`, `ASSISTS.SSE_AVX_MIX`, `FP_ARITH_DISPATCHED.*`, `FP_ARITH_INST_RETIRED.*`, and `FP_ARITH_INST_RETIRED2.*`. The retired-instruction events distinguish scalar single/double, 128-bit, 256-bit, and 512-bit packed single/double, vector/scalar aggregate aliases, FLOP-width categories, and half-precision variants such as `FP_ARITH_INST_RETIRED2.512B_PACKED_HALF`.

## Control flow
There is no code-level control flow. During perf generation, each JSON object becomes a named event record. At runtime, selecting an event causes perf to program the encoded event selector and unit mask into one of the allowed core counters, optionally applying `CounterMask` for cycle-style events such as divider active cycles.

## Dependencies
The file depends on Sapphire Rapids PMU encodings for FP arithmetic and assist events. It also depends on perf's schema interpretation for counter constraints and counter masks. Metrics that estimate FLOP rates depend on consistent interpretation of retired FP event widths and the distinction between instruction counts and operation counts.

## Integration points
These events are natural inputs for HPC and top-down metric groups, especially `Flops`, `Compute`, `FpScalar`, `FpVector`, and `tma_fp_arith_group` as named in the sibling `metricgroups.json`. They also interact with pipeline events such as divider activity and port utilization when diagnosing whether floating-point code is front-end, execution-port, divider, or memory limited.

## Risks
The key risk is confusing instruction counts with FLOP counts, particularly for packed vectors and half-precision instructions. Another risk is double-counting if formulas combine aggregate aliases such as `FP_ARITH_INST_RETIRED.VECTOR` with width-specific retired events. Assist events can be rare but high impact, so sampling thresholds and event grouping should be chosen carefully.

## Test/build signals
Build validation should parse the JSON and generate perf event tables without missing fields. Runtime smoke tests can check that `perf list` includes representative events like `FP_ARITH_INST_RETIRED.512B_PACKED_DOUBLE` and `FP_ARITH_INST_RETIRED2.SCALAR_HALF`. Metric validation should check that FP formulas resolve these names and that counter constraints allow common FP event groups on the eight generic core counters.
