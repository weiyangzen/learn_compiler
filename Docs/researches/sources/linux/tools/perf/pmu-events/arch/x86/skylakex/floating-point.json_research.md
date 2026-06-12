# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/floating-point.json

## Purpose

This JSON file defines Skylake-X core PMU events for retired floating-point arithmetic instructions and floating-point/SSE assist cycles. It provides perf with symbolic events for scalar, 128-bit, 256-bit, and 512-bit SIMD floating-point work, along with aggregate FLOP-width aliases.

The file contains 13 event records. It is the raw event source for Skylake-X floating-point utilization metrics and HPC-oriented command lines.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`.

The main event family is `FP_ARITH_INST_RETIRED.*`, which uses event code `0xC7` and different masks for scalar single/double, scalar aggregate, 128-bit packed single/double, 256-bit packed single/double, 512-bit packed single/double, vector aggregate, and FLOP-width aliases such as `4_FLOPS` and `8_FLOPS`. `FP_ASSIST.ANY` uses event code `0xCA`, mask `0x1e`, and `CounterMask: 1` to count cycles with input/output SSE or x87 floating-point assists.

All records are constrained to core counters `0,1,2,3`, with sampling defaults set through `SampleAfterValue`.

## Control Flow

The file is declarative. Perf parses the event table at build time, then runtime event lookup maps names such as `FP_ARITH_INST_RETIRED.512B_PACKED_SINGLE` to event code `0xC7`, the matching umask, generic core counter constraints, and sampling defaults.

The event family implies an analysis flow: use scalar/vector or aggregate FLOP-width records for broad characterization, then drill into element width and precision-specific events when a workload's SIMD mix needs diagnosis. `FP_ASSIST.ANY` is the follow-up event for cases where floating-point assists may explain unexpectedly low throughput.

## Dependencies

These definitions depend on the Skylake-X core PMU backend and the counter capacity declared for the `core` unit in `counter.json`. They also depend on hardware semantics for AVX, AVX-512, scalar SIMD, x87/SSE assists, and the documented convention that some DPP and fused multiply-add/subtract instructions count twice because they perform two calculations per element.

Higher-level metric files can depend on these names for FLOP rate and FP arithmetic utilization formulas.

## Integration Points

The events integrate with `perf stat -e` for counting retired FP instruction classes and with `perf record -e` using the provided sample-after values. They are natural inputs for HPC profiling, vectorization checks, and Topdown compute-bound follow-up analysis.

The `PublicDescription` text is part of the user-facing contract because it explains how to convert event counts into operation counts for different vector widths and warns that DAZ and FTZ flags in `MXCSR` need to be set when using these events.

## Risks

The main risk is interpreting instruction counts as FLOP counts without applying the width and instruction semantics described by each record. FMA and DPP instructions can increment differently from simple arithmetic, and the aggregate aliases share masks in ways that require careful explanation. DAZ/FTZ requirements also mean floating-point mode can affect measurement validity.

Counter pressure is possible because all events use the four generic core counters. `FP_ASSIST.ANY` counts cycles with assists rather than the number of assist events, so it should not be compared directly with retired arithmetic instruction counts.

## Test/Build Signals

Source validation is successful JSON parsing and a 13-record array with 12 `FP_ARITH_INST_RETIRED.*` records plus `FP_ASSIST.ANY`. Build validation is successful perf pmu-events generation with accepted `CounterMask` on the assist event and sampling metadata on all records.

Runtime smoke tests on matching Skylake-X hardware include `perf stat -e FP_ARITH_INST_RETIRED.SCALAR,FP_ARITH_INST_RETIRED.VECTOR`, `perf stat -e FP_ARITH_INST_RETIRED.512B_PACKED_DOUBLE`, and `perf stat -e FP_ASSIST.ANY`. A useful workload signal is that vector-width-specific events rise under matching AVX/AVX-512 kernels and remain low for scalar-only workloads.
