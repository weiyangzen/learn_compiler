# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/floating-point.json

## Purpose

`floating-point.json` defines Haswell Xeon PMU events for floating-point, SIMD, and vector-transition behavior. It covers AVX instruction counting, FP and SIMD assists, x87 assists, SIMD move elimination, and AVX-to-SSE or SSE-to-AVX transition assists.

## Important APIs/Data Structures

The file is a JSON array of event descriptors. Fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, and optional `CounterMask` and `Errata`. Event families include `AVX_INSTS.ALL`, `FP_ASSIST.*`, `MOVE_ELIMINATION.*`, and `OTHER_ASSISTS.*`.

## Control Flow

Perf imports each descriptor into generated Haswell Xeon event metadata. Runtime event selection programs the core PMU with the event code, unit mask, counter list, and optional counter mask. Events such as `FP_ASSIST.ANY` use `CounterMask: 1` to count cycles with assists rather than plain occurrences.

## Dependencies

The descriptors depend on Haswell Xeon core PMU encodings and perf support for event modifiers. The AVX and assist events also depend on hardware definitions that may approximate instruction or transition behavior rather than exact architectural instruction counts.

## Integration Points

This file supplies floating-point and SIMD-related raw events to perf. These events can support workload characterization, vectorization checks, assist diagnosis, and metrics that classify compute-heavy behavior or costly FP/vector transitions.

## Risks

The `AVX_INSTS.ALL` description is approximate and may include non-arithmetic or non-obvious 256-bit operations, so users can overinterpret it as exact FLOP accounting. Assist events have different occurrence-versus-cycle semantics, and losing `CounterMask` would change reported meaning. Errata annotations need to remain attached to affected entries.

## Test/Build Signals

Signals include valid JSON, successful event table generation, `perf list` showing the floating-point event names, and `perf stat` accepting representative AVX, FP assist, move elimination, and transition-assist events on Haswell Xeon hardware. Workload checks should show AVX events increasing under vectorized code and transition-assist events reacting to mixed SSE/AVX code.
