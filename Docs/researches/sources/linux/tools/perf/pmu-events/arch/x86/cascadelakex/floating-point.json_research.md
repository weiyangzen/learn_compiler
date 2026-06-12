# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/floating-point.json

## Purpose

`floating-point.json` defines Cascade Lake Xeon perf event aliases for retired floating-point arithmetic instructions and floating-point assist cycles. It is data for perf's PMU event table generator, not executable code.

The file lets users and metrics distinguish scalar, 128-bit, 256-bit, and 512-bit SIMD floating-point work, single versus double precision work, aggregate FLOP-width buckets, AVX-512 BF16-related encodings, and SSE/x87 assist behavior.

## Important APIs/Data Structures

The top-level structure is a flat JSON array with 16 event objects. The event-object fields are:

- `EventName`: perf alias, including `FP_ARITH_INST_RETIRED.128B_PACKED_DOUBLE`, `FP_ARITH_INST_RETIRED.256B_PACKED_SINGLE`, `FP_ARITH_INST_RETIRED.512B_PACKED_DOUBLE`, `FP_ARITH_INST_RETIRED.SCALAR`, `FP_ARITH_INST_RETIRED.VECTOR`, `FP_ARITH_INST_RETIRED2.512BIT_PACKED_BF16`, and `FP_ASSIST.ANY`.
- `EventCode`: hardware event select. The file uses `0xC7` for the main `FP_ARITH_INST_RETIRED.*` family, `0xCF` for `FP_ARITH_INST_RETIRED2.*` BF16 aliases, and `0xCA` for `FP_ASSIST.ANY`.
- `UMask`: subevent mask distinguishing scalar, vector width, precision, aggregate FLOP bucket, or assist class.
- `Counter`: all entries allow generic counters `0,1,2,3`.
- `CounterMask`: present on `FP_ASSIST.ANY` to count cycles with at least one assist condition.
- `SampleAfterValue`: default sampling period metadata.
- `BriefDescription` and `PublicDescription`: user-facing descriptions, including operation coverage and caveats.

Most events use `EventCode` `0xC7` and differ only by `UMask`. These entries count retired SIMD floating-point arithmetic instructions, with descriptions explaining how many operations each count represents for packed single, packed double, scalar, and FMA-style instructions.

## Control Flow

There is no code path inside this file. The effective flow is:

1. Perf's pmu-events tooling parses the 16 event aliases.
2. Generated event tables expose each `EventName` for Cascade Lake Xeon.
3. When a user selects an alias, perf programs the core PMU using `EventCode`, `UMask`, supported `Counter` values, and optional counter-mask metadata.
4. Metrics in `clx-metrics.json` can consume these aliases for instruction-mix, FLOP, and Top-Down floating-point breakdowns.

The data groups several variants under shared hardware events. Correct behavior depends on the event select plus unit mask pair, not on the event select alone.

## Dependencies

- Perf's event JSON parser and x86 core PMU programming support.
- Cascade Lake Xeon PMU definitions for `FP_ARITH_INST_RETIRED`, `FP_ARITH_INST_RETIRED2`, and `FP_ASSIST`.
- CPU architectural behavior for SSE, AVX, AVX-512, scalar/packed precision classes, and assist handling.
- The descriptions note that DAZ and FTZ flags in `MXCSR` need to be set for these floating-point arithmetic events, which is a measurement-condition dependency for reliable interpretation.

## Integration Points

This file integrates directly with `clx-metrics.json` metrics such as `tma_fp_arith`, `tma_fp_scalar`, `tma_fp_vector`, `tma_fp_vector_128b`, `tma_fp_vector_256b`, `tma_fp_vector_512b`, and instruction-mix metrics for AVX/scalar arithmetic. Users may also select the aliases directly with `perf stat -e`.

The `FP_ASSIST.ANY` event is a separate integration point for assist and latency analysis. It can feed metrics that classify heavy operations or floating-point assist overhead rather than retired arithmetic throughput.

## Risks

- Event aliases with the same `EventCode` are distinguished by `UMask`; a wrong mask silently measures a different precision or vector-width class.
- Some descriptions state that FMA or DPP-style instructions count twice because they perform multiple calculations per element. Consumers must not treat every count as exactly one scalar operation.
- The BF16 aliases state that they are supported on Cooper Lake and not Cascade Lake, even though this file is under `cascadelakex`; using them without hardware support can mislead users or fail at runtime.
- Measurement interpretation depends on `MXCSR` DAZ/FTZ state as described in the public descriptions.
- Aggregate masks such as `FP_ARITH_INST_RETIRED.VECTOR`, `4_FLOPS`, and `8_FLOPS` overlap conceptually with more specific scalar/vector-width aliases, so dashboards must avoid double-counting.

## Test/Build Signals

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/floating-point.json` should report 16 entries.
- The observed key set is `BriefDescription`, `Counter`, `CounterMask`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`.
- Event-code distribution is 12 entries for `0xC7`, 3 entries for `0xCF`, and 1 entry for `0xCA`.
- Perf pmu-events generation should expose representative aliases such as `FP_ARITH_INST_RETIRED.SCALAR`, `FP_ARITH_INST_RETIRED.512B_PACKED_SINGLE`, and `FP_ASSIST.ANY`.
- Runtime tests on supported hardware should compare direct `perf stat -e` counts against related floating-point metrics to confirm formula and alias resolution.
