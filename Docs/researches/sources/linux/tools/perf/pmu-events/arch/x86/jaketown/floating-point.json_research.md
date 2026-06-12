# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/floating-point.json

## Purpose

This file defines JakeTown core PMU events for floating-point execution and assist behavior. It covers FP assists for SIMD and x87 inputs/outputs, scalar and packed SSE or AVX-128 computational FP uops, x87 computational uops, AVX/SSE transition assists, AVX store assists, and 256-bit SIMD FP computation.

## Important APIs/data structures

The file is a JSON array of 15 event descriptors. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `BriefDescription`; `FP_ASSIST.ANY` also uses `CounterMask`.

The event families are `FP_ASSIST`, `FP_COMP_OPS_EXE`, `OTHER_ASSISTS`, and `SIMD_FP_256`. The `FP_COMP_OPS_EXE` entries distinguish scalar single, scalar double, packed single, packed double, and x87 activity. The `SIMD_FP_256` entries distinguish 256-bit packed single and packed double operations.

## Control flow

There is no executable flow. Perf imports the descriptors and later maps selected event names to event select and unit-mask programming on the core PMU. The `CounterMask` on `FP_ASSIST.ANY` changes the event into a cycle-qualified assist signal rather than a simple sum of all assist subevents.

## Dependencies

The file depends on JakeTown core PMU encodings for event codes `0x10`, `0x11`, `0xC1`, and `0xCA`. It also depends on perf's event parser understanding counter masks and sample-after defaults. Some descriptions use architectural terminology such as SSE, AVX-128, AVX-256, GSSE, SIMD, and x87, so the event meanings depend on the processor's implementation of those instruction classes.

## Integration points

These events integrate with perf's symbolic event list and with topdown or HPC metrics that estimate FP scalar/vector work. `jkt-metrics.json` references `FP_COMP_OPS_EXE.SSE_SCALAR_*`, `FP_COMP_OPS_EXE.SSE_PACKED_*`, `SIMD_FP_256.PACKED_*`, and `FP_COMP_OPS_EXE.X87` in formulas for FP arithmetic, scalar FP, vector FP, 128-bit vector use, 256-bit vector use, and x87 use.

## Risks

The computational events count issued uops, not necessarily source-level floating-point operations. Formulas may overcount certain instruction forms, and the metric file explicitly warns about FMA-style double counting in later formulas. Assist events are different from normal execution events and often indicate slow paths or transition penalties.

The brief description for `FP_COMP_OPS_EXE.X87` appears truncated at the end, so consumers should not rely on that text as the sole source of semantics.

## Test/build signals

Validation should confirm that the JSON parses to 15 entries and that every entry has event code, unit mask, counter set, and sample-after value. Runtime signals include `perf list` showing the FP event names and `perf stat` producing plausible counts for workloads with scalar SSE, packed AVX, x87, or AVX/SSE transition behavior.
