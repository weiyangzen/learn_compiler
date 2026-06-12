# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/floating-point.json

## Purpose

`floating-point.json` defines Rocket Lake PMU events for floating-point assists and retired floating-point arithmetic instruction classes. It gives Linux `perf` named events for scalar, vector, packed single/double, and FLOP-width-oriented accounting.

The file is small but important for HPC, vectorization, and instruction-mix analysis on Rocket Lake.

## Important APIs/Data Structures

The file is a JSON array of 13 event descriptor objects. The main fields are `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`.

Event families are:

- `ASSISTS.FP`: floating-point assist occurrences using event code `0xc1` and mask `0x2`.
- `FP_ARITH_INST_RETIRED.*`: retired floating-point arithmetic instructions using event code `0xc7` with masks for scalar single/double, 128-bit packed single/double, 256-bit packed single/double, 512-bit packed single/double, aggregate scalar/vector categories, and 4-FLOP or 8-FLOP groupings.

All records list counters `0,1,2,3,4,5,6,7`, making them normal core programmable events in this metadata.

## Control Flow

The JSON has no executable control flow. Perf's PMU event tooling reads it into generated event tables. When a user or metric selects an `FP_ARITH_INST_RETIRED.*` or `ASSISTS.FP` event, perf maps the name to the event code and unit mask, schedules it on an allowed counter, and reports counts or samples.

Metrics can combine the scalar, vector, single, double, and packed-width records to estimate floating-point instruction mix and vectorization behavior.

## Dependencies

This file depends on the perf PMU JSON schema, Rocket Lake floating-point PMU encodings, and kernel PMU support for the programmable core counters listed in `Counter`. It also depends on hardware definitions of retired floating-point arithmetic classes and assist semantics.

The aggregate events such as `FP_ARITH_INST_RETIRED.SCALAR`, `.VECTOR`, `.4_FLOPS`, and `.8_FLOPS` depend on masks that combine lower-level categories correctly.

## Integration Points

These events integrate with `perf list`, `perf stat`, sampling, and higher-level floating-point or HPC metric groups. They are natural inputs for metrics that report scalar versus vector execution, packed single versus double usage, wide-vector utilization, and floating-point assist overhead.

They also complement pipeline events: high assist counts can explain stalls, while FP arithmetic retirement counts explain useful computation mix.

## Risks

Mask accuracy is the main risk. Several events share `EventCode: 0xc7`, so the `UMask` value is the only distinction between scalar, packed width, precision, and aggregate classes. A wrong aggregate mask can double-count, undercount, or mislabel instruction classes.

Another risk is interpreting instruction counts as FLOP counts without accounting for operation width and instruction semantics. The PMU events count retired instruction categories; consumers must apply the correct conversion when deriving FLOP rates.

## Test/Build Signals

Useful signals include JSON validation, successful perf PMU event table generation, and `perf list` showing `ASSISTS.FP` and representative `FP_ARITH_INST_RETIRED.*` events. Runtime tests on Rocket Lake should compare scalar floating-point kernels, packed vector kernels, and workloads that trigger FP assists to confirm the expected event families move.
