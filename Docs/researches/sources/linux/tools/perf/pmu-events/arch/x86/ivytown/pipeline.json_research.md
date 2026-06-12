# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/pipeline.json

## Purpose
This file is the IvyTown x86 perf PMU event catalog for pipeline-oriented core events. It defines 126 JSON objects that describe arithmetic divider activity, branch execution and retirement, clock and instruction counts, cycle activity, stalls, machine clears, port dispatch, issued uops, executed uops, and retired uops. The file is data consumed by perf's PMU event tooling; it does not implement executable control logic.

## Important APIs/data structures
The top-level data structure is a JSON array of event descriptor objects. Every event has `EventName`, `BriefDescription`, `Counter`, and `SampleAfterValue`. Most entries also carry hardware encoding fields such as `EventCode` and `UMask`; optional modifier fields include `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, and `PEBS`. `PublicDescription` is present for most, but not all, entries and supplies user-facing text for `perf list`.

Event names use perf's dotted naming convention, such as `BR_INST_EXEC.ALL_BRANCHES`, `CYCLE_ACTIVITY.STALLS_L2_PENDING`, and `UOPS_RETIRED.RETIRE_SLOTS`. The prefix before the dot groups related measurements. In this file the largest groups are `CYCLE_ACTIVITY` with 14 entries, `BR_INST_EXEC` with 13 entries, `UOPS_DISPATCHED_PORT` with 12 entries, and `UOPS_EXECUTED` with 12 entries.

## Control flow
There is no runtime branching in this source file. The effective control flow is the consuming perf pipeline: parse this JSON table, select entries matching the IvyTown CPU model, expose event names and descriptions through perf listing commands, translate selected events into raw PMU encodings, and program the listed counters with the modifiers supplied by each object.

The event modifiers change how the hardware event is interpreted. For example, `CounterMask` and `EdgeDetect` turn some cycle or activity encodings into threshold or edge counts, `Invert` reverses threshold tests, `AnyThread` expands counting scope where supported, and `PEBS` marks events with precise-event support.

## Dependencies
The file depends on perf's pmu-events JSON schema and on IvyTown hardware PMU semantics for each event code, unit mask, counter constraint, and modifier. It also depends on the surrounding x86 CPU-map machinery to associate this IvyTown table with the correct processor family/model at build or runtime.

Within the file, related events share encodings and differ by `UMask` or modifiers. Branch execution entries share event code `0x88`, branch misprediction execution entries share `0x89`, branch retirement entries share `0xC4`, and many cycle-activity entries combine event `0xA3` with counter masks and inversion to express stall conditions.

## Integration points
The direct integration point is the perf PMU event database under `tools/perf/pmu-events`. Generated perf tables use these objects to support named events in commands such as `perf list`, `perf stat -e`, and `perf record -e` on matching IvyTown systems. The `SampleAfterValue` fields provide default sampling periods, while `Counter` restricts scheduling to supported programmable counters.

This file also integrates with higher-level analysis workflows that use event families as building blocks: branch behavior can be measured through `BR_INST_EXEC`, `BR_INST_RETIRED`, `BR_MISP_EXEC`, and `BR_MISP_RETIRED`; frontend and backend pressure can be inferred from `CYCLE_ACTIVITY`, `RESOURCE_STALLS`, `ILD_STALL`, `LSD`, and `UOPS_*`; execution-port pressure is exposed through `UOPS_DISPATCHED_PORT.PORT_*` entries.

## Risks
Because this is declarative hardware data, small encoding mistakes have large diagnostic impact. A wrong `EventCode`, `UMask`, `CounterMask`, or `Invert` value can silently produce plausible but incorrect measurements. Missing `PublicDescription` fields reduce discoverability but should not block event programming.

Several events intentionally omit either `EventCode` or `UMask`, including fixed or pseudo-fixed events such as `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, and some all-branch retired aliases. Consumers must tolerate those omissions according to perf's schema rules. PEBS flags also require care: marking an event as precise when the hardware does not support that precise mode can break sampling expectations.

## Test/build signals
The file parses successfully as JSON and contains 126 event objects. The observed optional-field coverage is: `PEBS` on 12 entries, `AnyThread` on 13 entries, `Invert` on 8 entries, `CounterMask` on 36 entries, and `EdgeDetect` on 4 entries.

Useful validation signals are perf pmu-events JSON validation, generated table compilation, and command-level checks that IvyTown event names appear in `perf list` and can be resolved by `perf stat -e <event>`. Since this file is hardware-specific, behavioral validation ultimately requires an IvyTown-compatible system or a test harness that verifies the generated encodings against expected event-code, unit-mask, and modifier values.
