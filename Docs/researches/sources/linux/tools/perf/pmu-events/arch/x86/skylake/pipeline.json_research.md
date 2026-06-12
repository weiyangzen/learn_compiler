# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/pipeline.json

## Purpose

This file defines Skylake pipeline, branch, clock, execution, retirement, resource-stall, and uop-flow PMU events for perf. It is the broadest core-pipeline event category and supports both direct low-level measurement and top-down-style metrics.

## Important APIs/data structures

The file is a JSON array of 101 event records. Standard fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and descriptions. Optional fields include `CounterMask`, `AnyThread`, `EdgeDetect`, `Invert`, `PEBS`, and `Errata`.

Major families include arithmetic divider activity, retired and mispredicted branch events, core and thread clock events, cycle activity for L1D/L2/memory stalls, execution port utilization, instruction retirement and decoding, interrupt/machine-clear recovery, load blocks, loop stream detector events, resource stalls, reservation station empty cycles, dispatched-port uops, executed uops, issued uops, and retired uops.

## Control flow

The file is declarative. Perf translates each alias into PMU selector fields and optional qualifiers such as counter masks or any-thread scope. Hardware then increments counters for matching pipeline states, retired instruction classes, cycle conditions, or uop movement through execution and retirement.

## Dependencies

The definitions depend on Skylake core PMU semantics and the perf PMU event schema. PEBS branch and instruction-retired events depend on precise sampling support. Several records depend on errata metadata, especially branch-retired and instruction-retired events affected by `SKL091` and `SKL044`.

## Integration points

These events are central to `perf stat`, `perf record`, and higher-level Skylake metrics. They integrate with `metricgroups.json` groups such as `Pipeline`, `Branches`, `BrMispredicts`, `BadSpec`, `Retire`, `PortsUtil`, `Compute`, `Backend`, `MachineClears`, `SMT`, and multiple `tma_*` categories. `ILD_STALL.LCP` also overlaps conceptually with the front-end alias `DECODE.LCP`.

## Risks

Counter semantics vary widely in this file: some events count occurrences, some count cycles, some are thresholded with `CounterMask`, and some use `AnyThread`. Treating them uniformly in derived metrics can produce incorrect ratios. Errata-bearing branch and instruction-retired events need careful documentation. PEBS variants such as `BR_INST_RETIRED.ALL_BRANCHES_PEBS`, `BR_MISP_RETIRED.ALL_BRANCHES_PEBS`, and precise instruction-retired events should not be confused with their non-PEBS counterparts.

## Test/build signals

Static validation should parse the JSON and check required fields for all records, plus valid optional-field usage for `PEBS`, `AnyThread`, `CounterMask`, `EdgeDetect`, and `Invert`. Perf PMU event generation and `perf list` are the primary integration checks. Runtime smoke testing can sample representative aliases from clock, branch, cycle-activity, port-dispatch, uops-executed, and uops-retired families.
