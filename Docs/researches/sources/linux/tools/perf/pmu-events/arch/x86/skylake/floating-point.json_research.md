# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/floating-point.json

## Purpose

This file defines Skylake floating-point arithmetic and FP-assist PMU events for perf. It focuses on retired SIMD floating-point instruction classes and cycles with SSE/x87 assist activity.

## Important APIs/data structures

The file is a JSON array of 10 event objects. The dominant family is `FP_ARITH_INST_RETIRED.*`, all using event code `0xC7` with different `UMask` values for scalar, 128-bit packed, 256-bit packed, vector-wide, and combined four-FLOP categories. `FP_ASSIST.ANY` uses event code `0xCA`, `UMask` `0x1e`, and `CounterMask` `1` to count cycles with input or output SSE/x87 assists.

Each event record includes `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and descriptions. The public descriptions for arithmetic events document how many computational operations each event count represents and warn that DAZ and FTZ flags in `MXCSR` need to be set when using these events.

## Control flow

There is no code control flow. Perf maps requested aliases to raw event encodings. At measurement time, the processor increments the selected counters according to retired instruction class or assist-cycle semantics.

## Dependencies

The file depends on Skylake's floating-point PMU event definitions and on perf's event JSON schema. The arithmetic events assume Skylake support for classifying retired SIMD scalar, packed single, packed double, 128-bit, and 256-bit instructions through `FP_ARITH_INST_RETIRED`.

## Integration points

These aliases support direct `perf stat`/`perf record` use and higher-level metrics that reason about scalar versus vector FP work, FLOP-like activity, and assist overhead. The group names in `metricgroups.json`, including `Flops`, `FpScalar`, `FpVector`, `HPC`, and `tma_fp_*` groups, are natural metric integration points for these events.

## Risks

Counts are not always one instruction equals one operation. Packed events represent multiple lane operations, and DPP or FMADD/FMSUB-style instructions may count twice. Users and metrics must account for those semantics before deriving FLOP rates. The DAZ/FTZ requirement in the descriptions is also important; without the expected floating-point environment, measurements may not match intended interpretations.

## Test/build signals

JSON parsing should succeed and every event should expose `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`. Runtime smoke tests can list the aliases with `perf list` on Skylake and measure representative scalar, 128-bit, 256-bit, and assist-heavy workloads to confirm that aliases resolve and counters increment.
