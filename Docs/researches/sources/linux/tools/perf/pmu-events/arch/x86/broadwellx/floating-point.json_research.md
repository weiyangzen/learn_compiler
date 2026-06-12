# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/floating-point.json

## Purpose

This file defines BroadwellX floating-point raw PMU events for perf. It is an array of 22 event records centered on retired floating-point arithmetic instruction categories, including scalar, packed, 128-bit, 256-bit, single-precision, double-precision, x87, SIMD, and arithmetic-assist related events. The events support user-visible perf counts and higher-level metrics that estimate floating-point utilization and FLOP rates.

## Important APIs/data structures

The file uses the standard pmu-events event descriptor shape:

- `EventName`: named event such as `FP_ARITH_INST_RETIRED.128B_PACKED_DOUBLE`, `FP_ARITH_INST_RETIRED.256B_PACKED_SINGLE`, `FP_ARITH_INST_RETIRED.SCALAR`, or other floating-point retirement categories.
- `EventCode`: hardware event select value; the visible sample is dominated by `0xc7` for FP arithmetic retired subevents.
- `UMask`: subevent selector identifying scalar, vector width, precision, or aggregate categories.
- `Counter`: allowed programmable counters, generally `0,1,2,3`.
- `CounterMask`: optional field when an event needs cmask behavior.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and `PublicDescription`: detailed hardware semantics, including how many operations a counted instruction represents.
- `Errata`: present on selected records to indicate model-specific caveats.

## Control flow

The file has no executable control flow. perf maps a requested `EventName` to raw event encoding fields and programs the BroadwellX core PMU. Metrics in `bdx-metrics.json` then use these counts in formulas for floating-point categories, including scalar/vector split and approximate FLOPs per cycle.

Operationally, interpretation flows from instruction category to count to derived metric. For example, 128-bit packed double, 128-bit packed single, 256-bit packed double, and 256-bit packed single events represent different element widths and operation counts, so metric formulas weight or combine them differently.

## Dependencies

The event meanings depend on BroadwellX SSE/AVX/x87 retirement semantics. Descriptions mention MXCSR DAZ and FTZ flags for some arithmetic events, which affects expected use and interpretation. Derived metrics depend on these event names through `bdx-metrics.json`, especially floating-point and top-down compute groups.

## Integration points

The file feeds generated perf event tables and is exposed through `perf list` and `perf stat -e`. It integrates with BroadwellX metrics that reference `FP_ARITH_INST_RETIRED.*` names, including scalar/vector breakdowns and FLOP-like metrics. It also complements backend/core-bound top-down categories where floating-point arithmetic can be part of utilization analysis.

## Risks

The major risk is semantic misinterpretation. Several events count instructions, while descriptions explain implied operations per instruction; aggregate formulas must apply the correct weighting. Some fused or packed operations are counted in ways that may not equal source-level FLOP expectations. MXCSR mode assumptions and errata can make values misleading for workloads using denormals or special floating-point modes.

Another risk is overlap among aggregate and specific events. Selecting both a broad event and its subcategories can double-count if a metric treats them as independent.

## Test/build signals

The file should parse as JSON with 22 event records. Static checks should verify required raw event fields and confirm names referenced by `bdx-metrics.json` are present. The perf tools build should regenerate pmu-events tables without schema warnings. Runtime checks can list the events and run `perf stat` on scalar/vector floating-point microbenchmarks to confirm events schedule and counts vary in the expected direction.
