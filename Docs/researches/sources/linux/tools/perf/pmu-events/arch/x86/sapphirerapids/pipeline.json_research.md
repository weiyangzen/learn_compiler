# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/pipeline.json

## Purpose
This JSON file defines Sapphire Rapids core PMU events for pipeline-wide analysis: clocks, top-down slots, retiring, bad speculation, branches, machine clears, execution ports, resource stalls, uops, integer vectors, dividers, and load/store blocking. It is the broadest event category in this work item and supplies many base events for top-down performance analysis.

## Important APIs/data structures
The file is a JSON array of 124 event objects. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Modifiers include `CounterMask`, `Invert`, `EdgeDetect`, `MSRIndex`, `MSRValue`, and `Deprecated`.

Major families include `ARITH.*`, `ASSISTS.ANY`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `CYCLE_ACTIVITY.*`, `EXE.*`, `EXE_ACTIVITY.*`, `INST_RETIRED.*`, `INT_MISC.*`, `INT_VEC_RETIRED.*`, `LD_BLOCKS.*`, `LSD.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `RS.*`, `TOPDOWN.*`, `UOPS_DECODED.*`, `UOPS_DISPATCHED.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`.

## Control flow
The file is declarative. The build-time path parses each event and emits generated perf event records. Runtime selection programs the event selector, unit mask, and modifiers into core PMU counters. Top-down events such as `TOPDOWN.SLOTS`, `TOPDOWN.BACKEND_BOUND_SLOTS`, and `TOPDOWN.BAD_SPEC_SLOTS` are then consumed directly by perf metrics to attribute pipeline slots to broad bottleneck classes.

## Dependencies
The file depends on Sapphire Rapids PMU encodings for core pipeline events and on perf support for top-down slots, counter masks, inversion, edge detection, and deprecated-event metadata. Several names overlap conceptually with events in `frontend.json`, `memory.json`, and `floating-point.json`, so metric authors depend on stable naming and semantics across files.

## Integration points
This file integrates with nearly every higher-level Sapphire Rapids metric group, including `Pipeline`, `Backend`, `BadSpec`, `Branches`, `PortsUtil`, `Retire`, `TopdownL1`, and generated TMA groups such as `tma_backend_bound_group`, `tma_bad_speculation_group`, `tma_core_bound_group`, and `tma_ports_utilization_group`. It complements cache and memory events for memory-bound attribution and frontend events for fetch/decode attribution.

## Risks
Deprecated entries such as `ARITH.DIVIDER_ACTIVE`, `ARITH.FP_DIVIDER_ACTIVE`, `ARITH.INT_DIVIDER_ACTIVE`, `UOPS_EXECUTED.STALL_CYCLES`, and `UOPS_RETIRED.STALL_CYCLES` can preserve compatibility but should not be preferred in new formulas when replacement names are available. Top-down slot events require careful normalization; raw slot counts are not percentages until combined with the correct denominator. Counter constraints and heavy event grouping may cause multiplexing on complex perf stat runs.

## Test/build signals
Build validation should parse the JSON and generate perf tables without schema warnings. Runtime smoke tests can check representative names such as `TOPDOWN.SLOTS`, `CPU_CLK_UNHALTED.THREAD`, `BR_MISP_RETIRED.ALL_BRANCHES`, and `UOPS_DISPATCHED.PORT_0`. Metric validation should ensure top-down formulas resolve slot events correctly and avoid deprecated aliases unless compatibility coverage is intentional.
