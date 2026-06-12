# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/pipeline.json

## Purpose

`pipeline.json` defines Ice Lake Xeon core PMU aliases for pipeline-oriented performance analysis in Linux perf. The table covers arithmetic divider activity, hardware assists, retired branches and branch mispredictions, unhalted clocks, memory-stall cycle activity, execution-port utilization, decode and LSD behavior, machine clears, resource stalls, scheduler-empty cycles, top-down slots, dispatched/executed/issued/retired uops, and instruction retirement. These aliases let users and perf metrics refer to stable event names instead of raw event-select and umask encodings.

## Important APIs/data structures

The file is a JSON array with 93 event objects. Each object is a perf PMU event descriptor keyed primarily by `EventName`; common fields are `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`. Optional semantic fields include `CounterMask`, `Invert`, and `EdgeDetect`, which convert raw events into threshold-cycle predicates, inverted predicates, or edge-triggered counts.

Important event families include `ARITH`, `ASSISTS`, `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `EXE_ACTIVITY`, `ILD_STALL`, `INST_DECODED`, `INST_RETIRED`, `INT_MISC`, `LD_BLOCKS`, `LD_BLOCKS_PARTIAL`, `LOAD_HIT_PREFETCH`, `LSD`, `MACHINE_CLEARS`, `MISC_RETIRED`, `RESOURCE_STALLS`, `RS_EVENTS`, `TOPDOWN`, `UOPS_DECODED`, `UOPS_DISPATCHED`, `UOPS_EXECUTED`, `UOPS_ISSUED`, and `UOPS_RETIRED`. Representative aliases include `TOPDOWN.SLOTS`, `TOPDOWN.BACKEND_BOUND_SLOTS`, `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `UOPS_RETIRED.SLOTS`, `CYCLE_ACTIVITY.STALLS_TOTAL`, and `UOPS_DISPATCHED.PORT_0`.

## Control flow

This file is declarative metadata, so it has no runtime control flow of its own. During the perf build, the pmu-events tooling consumes the JSON record array and emits generated event tables. At runtime, `perf list`, `perf stat`, and `perf record` resolve an alias such as `BR_MISP_RETIRED.ALL_BRANCHES` or `UOPS_EXECUTED.STALL_CYCLES` to the encoded hardware event attributes from this file.

The analysis flow enabled by the data typically starts with clocks, slots, retired instructions, and top-down counters, then narrows into branch speculation, backend stalls, memory-stall cycles, resource stalls, uop dispatch/execution/retirement, and execution-port pressure. Entries using `CounterMask` and `Invert` are especially important for cycle classification, because they describe conditions such as stalls, low uop retirement, or minimum numbers of executed uops per cycle rather than simple occurrence counts.

## Dependencies

The event encodings depend on Ice Lake Xeon core PMU behavior, including support for the listed event-select values, umasks, programmable counters `0,1,2,3,4,5,6,7`, and fixed counters such as `CPU_CLK_UNHALTED.REF_TSC`. Perf's x86 PMU parser must understand the JSON schema fields, including counter masks, inversion, edge detection, fixed-counter aliases, and sample-after defaults.

This file also depends on naming consistency with neighboring Ice Lake Xeon PMU metadata and metric files. Top-down and derived metrics can reference these aliases for slot accounting, branch metrics, CPI/IPC normalization, backend-bound analysis, divider pressure, memory-stall classification, and uop throughput.

## Integration points

The aliases are user-visible through `perf list` and selectable in `perf stat -e` and `perf record -e`. They integrate with perf's metric engine as raw ingredients for top-down views and other formulas that need clocks, instructions, slots, branch behavior, uop flow, and stall cycles. Pipeline events complement cache, memory, frontend, floating-point, and uncore event files by providing the core execution context needed to interpret bottlenecks.

The file is architecture-specific: it should be selected only for matching Ice Lake Xeon models via perf's PMU event map. Because several event names match broad Intel conventions while encodings and details remain model-specific, correct CPU-model mapping is part of the integration contract.

## Risks

Incorrect `EventCode`, `UMask`, `CounterMask`, `Invert`, or `EdgeDetect` values can silently produce misleading measurements while still building successfully. Cycle events and count events are easy to mix incorrectly in metrics, especially for `CYCLE_ACTIVITY`, `EXE_ACTIVITY`, `UOPS_EXECUTED.*CYCLES*`, and `UOPS_RETIRED.*CYCLES*` aliases. SMT-sensitive clock aliases such as distributed or one-thread-active clocks can be misinterpreted if users compare thread-scoped and core-scoped measurements directly.

Some aliases describe similar domains at different pipeline stages, such as retired branches versus mispredicted retired branches, dispatched uops versus executed uops, and issued uops versus retired slots. Formulas or user analysis that combine these without respecting speculation, retirement, and slot semantics can create invalid ratios. Fixed-counter and programmable-counter events also have different scheduling constraints, so counter availability must be considered when composing large event groups.

## Test/build signals

Build-time signals are JSON validity, successful pmu-events table generation, and absence of duplicate or malformed `EventName` records. A quick structural check can confirm that the file remains a JSON array and that the expected fields parse for all 93 records.

Runtime signals include `perf list` showing Ice Lake Xeon pipeline aliases and `perf stat` resolving representative events such as `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `TOPDOWN.SLOTS`, `TOPDOWN.BACKEND_BOUND_SLOTS`, `BR_MISP_RETIRED.ALL_BRANCHES`, `CYCLE_ACTIVITY.STALLS_TOTAL`, `UOPS_EXECUTED.THREAD`, and `UOPS_RETIRED.SLOTS`. Microbenchmarks with branch-heavy code, divider-heavy code, memory stalls, and port pressure should move the corresponding event families in expected directions, and top-down metrics should resolve without missing-alias errors.
