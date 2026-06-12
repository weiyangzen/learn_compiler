# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/pipeline.json

## Purpose

`pipeline.json` defines Haswell-X core PMU events for branch execution and retirement, branch misprediction, clocks, cycle activity, instruction retirement, front-end stalls, load blocks, loop stream detector activity, machine clears, resource stalls, scheduler and ROB state, uop issue/execution/retirement, and execution port utilization. It is the main Haswell-X event catalog for pipeline and top-down slot analysis.

## Important APIs and Data Structures

- The file is a JSON array of 130 event objects.
- Standard fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- Semantic modifiers include `CounterMask`, `AnyThread`, `EdgeDetect`, `Invert`, `PEBS`, and `Errata`.
- Major event families include `ARITH`, `BR_INST_EXEC`, `BR_INST_RETIRED`, `BR_MISP_EXEC`, `BR_MISP_RETIRED`, `CPU_CLK_THREAD_UNHALTED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `ILD_STALL`, `INST_RETIRED`, `INT_MISC`, `LD_BLOCKS`, `LD_BLOCKS_PARTIAL`, `LOAD_HIT_PRE`, `LSD`, `MACHINE_CLEARS`, `MOVE_ELIMINATION`, `OTHER_ASSISTS`, `RESOURCE_STALLS`, `ROB_MISC_EVENTS`, `RS_EVENTS`, `UOPS_DISPATCHED_PORT`, `UOPS_EXECUTED`, `UOPS_EXECUTED_PORT`, `UOPS_ISSUED`, and `UOPS_RETIRED`.
- Execution port events cover ports 0 through 7, with `UOPS_EXECUTED_PORT.*_CORE` variants for core-wide views and `UOPS_DISPATCHED_PORT.*` variants for dispatch-side accounting.

## Control Flow

There is no code control flow in the file. Perf's PMU event generator parses the JSON and emits event lookup tables. At runtime, perf resolves event names into hardware event programming and applies modifiers such as counter masks, inversion, edge detection, any-thread scope, or PEBS precision.

The diagnostic flow enabled by this data starts from clock, instruction, and uop slot accounting, then drills into retiring, bad speculation, frontend stalls, backend/resource stalls, branch behavior, divider pressure, port pressure, load blocks, machine clears, loop stream detector delivery, and recovery cycles. Some entries are raw occurrence counts, while others are cycle predicates or thresholded cycle counts because of `CounterMask` and `Invert`.

## Dependencies

The definitions depend on Haswell-X PMU encodings, generic programmable counter availability, PEBS support, and perf support for counter masks, inversion, edge detection, and any-thread semantics. Derived formulas in `hsx-metrics.json` rely heavily on these events for CPI/IPC, top-down levels, branch misprediction, frontend bound, bad speculation, core bound, ports utilization, divider usage, instruction mix, SMT utilization, and system frequency metrics.

## Integration Points

Pipeline events are exposed directly through `perf stat` and `perf record`, and they are central operands for Haswell-X `perf stat -M` metrics. They integrate with memory, cache, frontend, floating-point, and other event files by providing the slot, cycle, branch, uop, and port context needed to interpret narrower subsystems. Clock and instruction-retired events also anchor normalization for most per-instruction, percentage, CPI, IPC, and utilization metrics.

## Risks

This file has broad blast radius because many derived metrics depend on it. Risks include incorrect event encodings, wrong speculative-versus-retired interpretation, stale errata handling, and lost modifiers that change an event from a cycle predicate to a raw count. `AnyThread` events can change scope from logical thread to physical core and must not be mixed carelessly with thread-scoped events. Port events are sensitive to SMT and scheduler behavior, and PEBS-marked retired events require hardware and kernel support for precise sampling.

## Test and Build Signals

Build validation should include JSON syntax and successful perf PMU table generation. Runtime checks should show `perf list` entries for representative families such as `INST_RETIRED`, `CPU_CLK_UNHALTED`, `UOPS_RETIRED`, `UOPS_EXECUTED_PORT`, `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CYCLE_ACTIVITY`, and `RESOURCE_STALLS`. Direct `perf stat` tests should resolve `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `UOPS_RETIRED.RETIRE_SLOTS`, `UOPS_EXECUTED.CORE`, `RESOURCE_STALLS.ANY`, and at least one port event. Microbenchmarks with branch-heavy, divider-heavy, stall-heavy, and port-saturating behavior should move the expected counters and keep dependent top-down metrics directionally consistent.
