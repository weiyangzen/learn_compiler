# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/floating-point.json

## Purpose

This JSON file defines Granite Rapids core floating-point PMU event aliases for perf. It contains 28 events covering floating-point assists, SSE/AVX transition assists, floating-point arithmetic dispatch by execution port or vector pipe, and retired floating-point arithmetic instruction classes by width and scalar/vector shape.

## Important APIs/Data Structures

The file is a top-level JSON array of event objects. Common fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. Some entries use `CounterMask`, especially for active-cycle style measurements such as `ARITH.FPDIV_ACTIVE`.

The largest family is `FP_ARITH_INST_RETIRED` with 12 aliases, followed by `FP_ARITH_INST_RETIRED2` with 7 aliases and `FP_ARITH_DISPATCHED` with 6 aliases. Two `ASSISTS` aliases count floating-point assists and SSE/AVX mixing assists. The entries do not declare `Unit`, so they are core PMU events.

## Control Flow

The file is declarative. Perf reads each JSON object and exposes the `EventName` as a selectable alias. At runtime, perf programs the core PMU event code, mask, optional counter mask, and sampling period. Suffixes choose whether the measurement is dispatch-side, retirement-side, assist-related, scalar, packed, 128-bit, 256-bit, 512-bit, or an estimated FLOP class.

## Dependencies

The table depends on Granite Rapids core PMU encodings for floating-point arithmetic and assist events. It depends on perf handling `SampleAfterValue` for sampling defaults and `CounterMask` for threshold or active-cycle interpretations. It also depends on consumers treating retired instruction families separately from dispatched-operation families because they answer different performance questions.

## Integration Points

These aliases integrate with perf's Granite Rapids core event catalog. They are useful with cache and memory events from the same architecture directory: floating-point retirement and dispatch events explain compute intensity, while cache events explain memory pressure. The event families also support higher-level FLOP or vectorization analysis when tooling derives metrics from scalar, packed, and width-specific retired counts.

## Risks

Dispatch events and retired events are not interchangeable; dispatch-side counts can reflect execution-port pressure while retired counts reflect architecturally completed work. Width-specific aliases can be misread if mixed with scalar or FLOP-class aliases without a clear normalization rule. Assist events indicate slow paths and may be rare, so sampling or multiplexing choices can strongly affect observed values.

## Test/Build Signals

The file parses as valid JSON. Build validation should preserve `CounterMask` and `SampleAfterValue` fields. Runtime smoke tests should show `ARITH.*`, `ASSISTS.*`, `FP_ARITH_DISPATCHED.*`, `FP_ARITH_INST_RETIRED.*`, and `FP_ARITH_INST_RETIRED2.*` aliases in perf's Granite Rapids event list and should allow representative counting or sampling commands on supported hardware.
