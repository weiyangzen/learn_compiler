# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/pipeline.json

## Purpose

`pipeline.json` defines Haswell client PMU events for core execution pipeline behavior. It includes arithmetic divider use, branch execution and retirement, branch misprediction, clock and reference-cycle accounting, move elimination, microcode sequencer activity, resource stalls, uop dispatch, and top-down slot accounting inputs.

## Important APIs/Data Structures

The file is a JSON array of event descriptors. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`; optional fields include `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, `PEBS`, and `Errata`. Major families include `ARITH.*`, `BR_INST_EXEC.*`, `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_*`, `IDQ_UOPS_NOT_DELIVERED.*`, `INT_MISC.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `UOPS_*`, and `UOP_DISPATCHES_CANCELLED.*`.

## Control Flow

Perf's generator converts each descriptor into named event metadata. Runtime selection programs the Haswell PMU with the listed event code, mask, counter constraints, and event modifiers. Events with `AnyThread`, edge detection, inversion, or counter masks require perf to preserve those extra attributes when building the event selector.

## Dependencies

The descriptors depend on Haswell core PMU encodings, counter availability, and perf support for precise or modifier-rich events. Haswell top-down metrics depend heavily on these events for branch speculation, retiring, frontend delivery, backend stalls, and slot-utilization formulas.

## Integration Points

This file is one of the main raw-event inputs for `hsw-metrics.json`. Branch and uop events feed top-down and pipeline metrics, clock events provide denominators and normalization, and resource-stall events connect low-level execution counters to user-facing bottleneck categories.

## Risks

Many entries share event codes and differ only by unit mask or modifiers, so a mask typo can silently change the measured subevent. Events with `CounterMask`, `Invert`, `EdgeDetect`, or `AnyThread` have scheduling and interpretation subtleties. PEBS-tagged retired branch events must remain aligned with actual precise-event support.

## Test/Build Signals

Signals include valid JSON, successful event table generation, `perf list` showing the pipeline event families, and `perf stat` accepting representative branch, clock, uop, and stall events. Metric-level tests should verify that Haswell top-down metrics using these events can be scheduled and produce sane percentages.
