# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/floating-point.json

## Purpose

This file defines Haswell floating-point, SIMD, AVX transition, and move-elimination PMU events for Linux perf. It is a JSON array of 10 descriptors.

The purpose is to expose performance counters for AVX instruction activity, floating-point assists, SIMD/x87 assist causes, SIMD move elimination, and AVX-to-SSE or SSE-to-AVX transition assists.

## Important APIs/Data Structures

Each descriptor contains:

- `EventName`: aliases under `AVX_INSTS`, `FP_ASSIST`, `MOVE_ELIMINATION`, or `OTHER_ASSISTS`.
- `EventCode`: `0xC6` for AVX instructions, `0xCA` for FP assists, `0x58` for move elimination, and `0xC1` for other assists.
- `UMask`: sub-event selector.
- `Counter`: always `0,1,2,3`.
- `CounterMask`: used by `FP_ASSIST.ANY` to count cycles with any assist.
- `Errata`: present on the AVX/SSE transition events.
- `SampleAfterValue`, `BriefDescription`, and mostly `PublicDescription`: metadata used by perf list and sampling defaults.

The family counts are `AVX_INSTS` with 1 entry, `FP_ASSIST` with 5 entries, `MOVE_ELIMINATION` with 2 entries, and `OTHER_ASSISTS` with 2 entries.

## Control Flow

The file is table data. Perf resolves an alias to the event selector and mask, applies the counter mask when present, and programs a Haswell core PMU counter. Users choose specific sub-events to distinguish SIMD input assists, SIMD output assists, x87 input assists, x87 output assists, and cycle-based aggregate assist activity.

## Dependencies

The data depends on Haswell core PMU definitions and perf's schema for core event descriptors. The transition-assist entries depend on errata annotations `HSD56` and `HSM57` being preserved for documentation and user caution.

Correct interpretation depends on understanding that `AVX_INSTS.ALL` is approximate and may include non-arithmetic or non-AVX instructions that use 256-bit operations, as stated in the descriptor text.

## Integration Points

The descriptors integrate with Haswell perf event tables and user workflows that diagnose floating-point slow paths, denormal or precision assists, vector transition penalties, and move-elimination effectiveness.

They complement frontend and cache metrics by identifying execution-domain causes that may explain stalls or unexpected cycles in SIMD-heavy workloads.

## Risks

`AVX_INSTS.ALL` is explicitly approximate and broader than arithmetic AVX/AVX2 instructions, so it should not be used as an exact vector arithmetic instruction count. The AVX/SSE transition events are errata-tagged, requiring caution in automated reporting.

`FP_ASSIST.ANY` counts cycles due to its `CounterMask`, whereas the sub-events count assist occurrences. Mixing these without normalization can produce misleading ratios.

## Test/Build Signals

The file is valid JSON and contains 10 descriptors. Build signals are successful pmu-events parsing and generated Haswell table compilation. Runtime signals include `perf list` displaying the four event families and `perf stat` accepting representative AVX, FP assist, move-elimination, and transition-assist aliases on Haswell hardware.
