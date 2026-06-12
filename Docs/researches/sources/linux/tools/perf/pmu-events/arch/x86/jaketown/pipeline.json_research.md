# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/pipeline.json

## Purpose

This file defines Jaketown core PMU events focused on execution pipeline behavior. It contains 127 event records covering branch execution and retirement, mispredictions, clock and instruction retirement events, dispatch and retire slot accounting, resource stalls, load blocks, machine clears, loop stream detector activity, port utilization, and related pipeline bottlenecks.

The file is a declarative source for perf event aliases. Its role is to encode the low-level PMU selectors and qualifiers needed for pipeline analysis and top-down style performance investigations.

## Important APIs/data structures

The top-level structure is a JSON array of event objects. Important field types include:

- `EventName`: symbolic event alias, grouped by prefixes such as `BR_INST_EXEC`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `RESOURCE_STALLS`, `UOPS_DISPATCHED_PORT`, and `UOPS_RETIRED`.
- `EventCode` and `UMask`: raw event selector and unit-mask values.
- `Counter`: legal counter set. Most entries allow `0,1,2,3`, but counter eligibility must still be preserved exactly.
- `CounterMask`, `EdgeDetect`, and `Invert`: qualifier fields for threshold, edge, or inverted counting semantics.
- `AnyThread`: used by any-thread variants of clock/recovery events.
- `PEBS`: used by precise branch and instruction-retired events.
- `SampleAfterValue`: suggested sampling period.
- `BriefDescription` and `PublicDescription`: short and detailed explanations.

Major event families include branch execution and misprediction (`BR_INST_EXEC`, `BR_MISP_EXEC`), retired branches (`BR_INST_RETIRED`, `BR_MISP_RETIRED`), clocks (`CPU_CLK_THREAD_UNHALTED`, `CPU_CLK_UNHALTED`), instruction and uop retirement (`INST_RETIRED`, `UOPS_RETIRED`), stalls (`RESOURCE_STALLS`, `RESOURCE_STALLS2`, `CYCLE_ACTIVITY`, `ILD_STALL`, `PARTIAL_RAT_STALLS`), and port dispatch (`UOPS_DISPATCHED_PORT`).

## Control flow

There is no direct control flow. The effective flow is:

1. Perf's PMU event generation tooling parses the array.
2. Each object becomes a Jaketown event alias with optional qualifier fields.
3. When an alias is selected, perf programs the PMU event selector and applies qualifiers such as edge detect, counter mask, invert, any-thread counting, or PEBS precision.
4. Metrics and user commands combine these aliases to diagnose frontend, backend, retirement, speculation, branch, and resource-stall behavior.

## Dependencies

The file depends on the Linux perf PMU event JSON schema and Jaketown-specific PMU encodings. It also depends on downstream support for event modifiers beyond `EventCode`/`UMask`, including `AnyThread`, `CounterMask`, `EdgeDetect`, `Invert`, and `PEBS`.

Some aliases describe speculative and retired events differently even when they share a family name, so consumers must not infer semantics solely from prefixes. The branch and uop families depend on exact umask values to separate conditional, taken, indirect, call, return, core-wide, and thread-specific variants.

## Integration points

This file is central to Jaketown pipeline and top-down analysis. It integrates naturally with metric groups such as `Pipeline`, `Branches`, `BrMispredicts`, `Backend`, `Frontend`, `Retire`, `BadSpec`, `PortsUtil`, `MachineClears`, `LSD`, and many `tma_*` groups.

It also complements `memory.json`: load-block, cycle-activity, and resource-stall events can explain symptoms that offcore or memory-latency events quantify. The clock and instruction events provide denominators for derived metrics such as IPC, stall percentage, and top-down slot attribution.

## Risks

The biggest risk is subtle semantic breakage from losing qualifier fields. `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, and `PEBS` materially change what is counted. A parser or conversion step that only keeps event code and umask would produce incorrect aliases.

Another risk is alias confusion among closely related branch and uop records. Many entries differ by only one condition, such as taken versus not-taken, retired versus executed, thread versus core, or port-specific versus core-wide counting. Copy/paste or normalization changes could cause duplicate names, misleading descriptions, or wrong formulas in dependent metrics.

Because this file supplies denominator events as well as bottleneck events, bad data here can distort many higher-level metrics.

## Test/build signals

The file parses as valid JSON with `jq empty` and contains 127 event records. Useful validation signals include successful PMU event table generation, no duplicate event aliases, preservation of all qualifier fields, and perf visibility for representative families such as `BR_INST_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `RESOURCE_STALLS.*`, and `UOPS_DISPATCHED_PORT.*`.
