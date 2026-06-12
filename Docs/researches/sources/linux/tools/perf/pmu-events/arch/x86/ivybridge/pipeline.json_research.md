# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/pipeline.json

## Purpose

This file defines Ivy Bridge core PMU events for pipeline, branch, retirement, execution-port, stall, and recovery analysis. The 126 descriptors cover branch execution and retirement, clock and instruction retirement, cycle activity, move elimination, resource stalls, machine clears, LSD use, and uop issue/dispatch/retirement behavior.

## Important APIs/Data Structures

The file is a JSON array of perf event descriptors. Each object uses fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, and sometimes `PublicDescription`, `SampleAfterValue`, `CounterMask`, `Invert`, `EdgeDetect`, `AnyThread`, and `PEBS`. Major families include `BR_INST_EXEC.*`, `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_*`, `CYCLE_ACTIVITY.*`, `INST_RETIRED.*`, `INT_MISC.*`, `RESOURCE_STALLS.*`, `UOPS_DISPATCHED_PORT.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`.

## Control Flow

There is no imperative control flow in the file. Perf's pmu-events generation reads the descriptors, emits architecture-specific event tables, and exposes the names as aliases. At runtime, `perf stat`, `perf record`, and related tools resolve a selected alias to its event code, unit mask, counter constraints, and modifier fields, then program the Ivy Bridge PMU accordingly.

## Dependencies

The data depends on Ivy Bridge architectural and model-specific PMU definitions. The schema is consumed by the Linux perf pmu-events tooling, and several entries rely on model semantics for precise events, counter masks, edge detection, and any-thread counting. Higher-level Ivy Bridge or Ivytown metrics may reference these event names when computing top-down pipeline categories.

## Integration Points

The aliases integrate with `perf list`, `perf stat -e`, sampling workflows, and generated metric expressions that need branch, cycle, stall, uop, or retire counters. The execution-port and uop families are especially important integration points for pipeline bottleneck analysis, while branch and recovery counters feed speculation and frontend/backend diagnosis.

## Risks

Many event families share a base event code and differ only by `UMask`, so an incorrect mask changes the event meaning. `CounterMask`, `Invert`, and `EdgeDetect` entries count cycles or transitions rather than simple occurrences. `AnyThread` and PEBS flags alter attribution and sampling expectations. Some events are speculative while others are retired, and mixing those categories can produce misleading ratios.

## Test/Build Signals

Useful signals include successful JSON parsing, successful pmu-events table generation, visibility of these aliases in `perf list` for Ivy Bridge, and runtime smoke tests where branch-heavy, divide-heavy, port-pressure, and stall-inducing microbenchmarks move the corresponding counters.
