# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/floating-point.json

## Purpose

This file defines Sierra Forest floating-point PMU events for Linux `perf`. It contains 13 core events for divider activity, retired floating-point operations, retired FP instruction widths, FP assists, and retired FP divider uops. It supports profiling workloads where FP throughput, instruction mix, or divider pressure matters.

## Important APIs/data structures

The file is a JSON array of event objects with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, and `Deprecated`. Event families include `ARITH.FPDIV_ACTIVE`, `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`.

## Control flow

There is no direct control flow. Perf's pmu-events tooling parses the event objects into Sierra Forest event metadata, and runtime perf commands use that metadata to configure the core PMU. Entries with `CounterMask` encode threshold behavior in the PMU configuration rather than in software branches.

## Dependencies

The file depends on Sierra Forest core PMU encodings and perf's support for event masks, counter masks, and deprecated-event metadata. It shares hardware counters with all other core PMU events. The FLOPS and instruction-width semantics must align with Intel's model documentation to avoid misleading arithmetic-intensity analysis.

## Integration points

Integration points include `perf stat` for FP operation totals, `perf record` sampling for FP-heavy code paths, and top-down or HPC-style metrics that combine FP counts with cycles and retired instructions. The deprecated markers inform tools and users that some event names should be avoided or replaced when possible.

## Risks

Two entries are marked `Deprecated`, so consumers should not build new stable workflows around them without checking replacements. FP operation counters can be misused if vector width, operation type, and instruction retirement are conflated. Divider-active events count activity, not necessarily retired operations.

## Test/build signals

Build signals are valid JSON and successful inclusion in generated Sierra Forest PMU tables. Runtime signals are `perf list` visibility for FP event names and `perf stat` counts on simple FP workloads. Tests should also confirm deprecated entries remain visible with the expected metadata rather than silently disappearing.
