# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/floating-point.json

## Purpose

This file defines Ivytown floating-point and SIMD PMU events. The 17 descriptors cover FP assists, SSE and x87 computation classes, SIMD move elimination, AVX/SSE transition assists, and 256-bit SIMD packed operation classes.

## Important APIs/Data Structures

The file is a JSON array of core event descriptors using `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, and often `PublicDescription`, `SampleAfterValue`, and `CounterMask`. Major families are `FP_ASSIST.*`, `FP_COMP_OPS_EXE.*`, `MOVE_ELIMINATION.*`, `OTHER_ASSISTS.*`, and `SIMD_FP_256.*`.

## Control Flow

Perf generation turns the descriptors into aliases. At runtime, selecting an alias programs the core PMU for the event-code/unit-mask pair. Some events measure executed operation classes, while others measure assists or transition penalties, so analysis usually pairs them with cycle and retired-instruction events.

## Dependencies

The entries depend on Ivytown core PMU definitions for FP, SIMD, and assist events. They also depend on perf's JSON schema and any metric formulas that reference these names for floating-point arithmetic or microcode-assist categories.

## Integration Points

These events integrate with FLOP-rate, vectorization, x87 usage, and AVX/SSE transition investigations. The operation-class events can feed compute metrics, while assist events connect floating-point behavior to pipeline stalls and microcode-sequencer activity.

## Risks

Executed FP operation counters are not always equivalent to source-level floating-point instruction counts. Assist events indicate exceptional or transition behavior and should not be summed with normal operation counts. Counter masks and event-family distinctions matter when separating scalar, packed, SSE, x87, and 256-bit SIMD behavior.

## Test/Build Signals

Signals include valid JSON, generated aliases visible in `perf list`, and runtime counters that respond to x87, scalar SSE, packed SSE, AVX 256-bit, denormal/assist-heavy, and AVX/SSE transition microbenchmarks.
