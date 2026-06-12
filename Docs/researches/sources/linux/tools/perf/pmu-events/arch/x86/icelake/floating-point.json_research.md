# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/floating-point.json

## Purpose

This file defines Ice Lake core floating-point performance events for Linux `perf`. It contains 13 event descriptors covering floating-point assists and retired floating-point arithmetic instructions split by scalar/vector width and precision.

The table lets perf expose names such as `ASSISTS.FP`, `FP_ARITH_INST_RETIRED.128B_PACKED_DOUBLE`, and `FP_ARITH_INST_RETIRED.SCALAR_SINGLE` for Ice Lake systems.

## Important APIs/Data Structures

Each JSON object is a PMU event descriptor with these fields:

- `EventName`: symbolic event name. The file has one `ASSISTS` event and twelve `FP_ARITH_INST_RETIRED` variants.
- `EventCode`: core PMU event selector.
- `UMask`: selector for floating-point assist type or arithmetic instruction class.
- `Counter`: allowed generic counters, consistently `0,1,2,3`.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and `PublicDescription`: user-facing descriptions.

The `FP_ARITH_INST_RETIRED` family distinguishes packed widths (`128B`, `256B`, `512B`) and scalar operations, each split between double and single precision. It also includes aggregate-style variants such as `2_FLOPS`, `4_FLOPS`, `8_FLOPS`, and `16_FLOPS`.

## Control Flow

The file is declarative. Perf's use is:

1. Parse the Ice Lake floating-point JSON during PMU table generation.
2. Convert event descriptors into symbolic lookup entries.
3. Resolve event names at runtime to event code, mask, counter constraints, and sample defaults.
4. Program core PMU counters to measure assists or retired arithmetic instruction classes.

The event-name suffixes encode the logical split between operation shape and precision; there is no procedural branching inside the file.

## Dependencies

The file depends on perf's PMU event schema, Ice Lake model selection, and kernel core PMU support for the listed event code and mask combinations. It also depends on consistent naming with other Ice Lake core event files that share counter constraints and sampling behavior.

## Integration Points

Integration points include:

- Perf PMU event generation and JSON validation.
- Perf list output for floating-point events.
- Runtime perf stat/record selection of floating-point assist and arithmetic-retirement events.
- Performance analysis workflows estimating vector width utilization, scalar/vector mix, precision mix, and floating-point assist overhead.

## Risks

The main risk is semantic interpretation. Some `FP_ARITH_INST_RETIRED` variants count instructions in categories associated with a number of FLOPs, while others name instruction shape and precision. Tools must not blindly sum all variants without understanding overlap or hardware-defined counting rules.

All events share the same visible counter set, so scheduling looks simple, but event masks remain critical. A wrong `UMask` would report a different precision or vector-width class.

Default `SampleAfterValue` choices may affect profiling granularity if users sample these events without overriding the period.

## Test/Build Signals

The file parsed successfully with `jq`, contains 13 event objects, and uses the expected fields: `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`. Event family counts are one `ASSISTS` record and twelve `FP_ARITH_INST_RETIRED` records. Useful validation signals are successful perf PMU table generation and expected `perf list` entries for the floating-point arithmetic and assist names.

