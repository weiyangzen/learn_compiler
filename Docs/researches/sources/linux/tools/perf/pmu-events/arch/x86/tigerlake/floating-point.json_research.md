# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/floating-point.json

## Purpose

This JSON file defines Tiger Lake floating-point arithmetic and FP-assist PMU events for perf. It enables named counting of retired scalar/vector FP instructions and microcode assists.

## Important APIs and Data Structures

The file is an array of 13 event records. Fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. `ASSISTS.FP` counts floating-point microcode assists. The `FP_ARITH_INST_RETIRED.*` family uses event code `0xc7` with masks for scalar single/double, 128-bit, 256-bit, 512-bit, vector aggregate, scalar aggregate, and FLOP-width aggregate views such as `4_FLOPS` and `8_FLOPS`.

## Control Flow

Perf maps the named event to the event selector and umask, then programs an eligible core counter. Retired FP arithmetic events count instruction classes, not directly normalized floating-point operations; descriptions explain how element count and FMA-style double counting affect interpretation. Sampling defaults provide a period for event-based sampling when used outside simple counting.

## Dependencies

The definitions depend on Tiger Lake PMU support for the retired FP arithmetic event and on perf preserving the precise umask distinctions between scalar, packed, vector, and FLOP aggregate categories. They also rely on the core counter inventory because all records list counters `0,1,2,3,4,5,6,7`.

## Integration Points

These events integrate with HPC, vectorization, and top-down analysis workflows. They pair naturally with pipeline divider events, turbo-license events, cache/memory events, and metric groups such as `Flops`, `FpScalar`, `FpVector`, and `Compute` described in `metricgroups.json`.

## Risks

The main risk is confusing instruction counts with mathematical FLOP totals. Packed widths, scalar widths, and FMA double-counting rules differ by event. 512-bit event names may be present even when workload or SKU behavior makes them rare or affected by frequency licensing. FP assists can be infrequent but expensive, so count magnitude alone may not represent stall cost.

## Test/Build Signals

Build validation should preserve all 13 FP records and their masks. Runtime signals include scalar FP tests increasing scalar events, vectorized tests increasing packed-width events, and exception-heavy or denormal workloads increasing `ASSISTS.FP`.
