# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereex/pipeline.json

## Purpose

This file defines 111 Westmere-EX PMU aliases for execution pipeline behavior. It covers arithmetic unit activity, branch prediction and branch retirement, core cycle accounting, instruction decode and queue activity, loop stream detector behavior, machine clears, resource stalls, uop decode/issue/execute/retirement, and selected retired SSE/instruction categories.

## Important APIs/Data Structures

The file is a JSON array of pmu-events records. Key fields include:

- `EventName`: aliases such as `ARITH.DIV`, `BR_INST_EXEC.ANY`, `BR_MISP_RETIRED.ALL_BRANCHES`, `CPU_CLK_UNHALTED.THREAD_P`, `INST_RETIRED.ANY_P`, `RESOURCE_STALLS.ANY`, `UOPS_EXECUTED.CORE_ACTIVE_CYCLES`, and `UOPS_RETIRED.ANY`.
- `EventCode` and `UMask`: hardware selector pair.
- `Counter`: allowed programmable counters, sometimes broad and sometimes restricted.
- `PEBS`: precise-event markers on retired branch, retired instruction, and retired SSE/uop-style events.
- `CounterMask`, `EdgeDetect`, and `Invert`: threshold and edge/inverted event configuration, for example on `ARITH.DIV`, `CPU_CLK_UNHALTED.TOTAL_CYCLES`, `INST_RETIRED.TOTAL_CYCLES`, and LSD activity.
- `AnyThread`: present on some cycle-style records to control thread aggregation semantics.
- `SampleAfterValue` and `BriefDescription`: sampling hint and user-facing description.

## Control Flow

There is no executable control flow in the file. Its implicit organization follows pipeline stages and diagnostic families: arithmetic, branch prediction/execution/retirement, clocks, decode and queue events, machine clears, stalls, and uop lifecycle events. Perf's generator turns each record into generated metadata used by event lookup and PMU programming.

## Dependencies

The file depends on the perf pmu-events schema and on Westmere-EX PMU event encodings. Correct operation depends on the generator preserving specialized PMU modifiers such as `PEBS`, `CounterMask`, `EdgeDetect`, `Invert`, and `AnyThread`. It also depends on `counter.json` for counter inventory.

## Integration Points

These aliases are central to perf-based top-down and pipeline diagnostics on Westmere-EX. They integrate with `frontend.json` for decode-specific counts, `floating-point.json` for floating-point/SSE execution detail, and the memory/cache event files when correlating stalls with memory behavior.

## Risks

Specialized fields are the main risk. If `CounterMask`, `Invert`, or `EdgeDetect` are dropped or misencoded, events that measure cycles above/below thresholds can become simple occurrence counters. PEBS annotations must be accurate because precise-retired events affect sampling semantics. The branch families have many similar names, so alias or mask mixups could confuse executed versus retired and mispredicted versus all-branch counts.

## Test/Build Signals

Expected signals are successful JSON parsing and pmu-events table generation. Schema checks should confirm all specialized fields survive generation. Representative alias tests should cover a PEBS event such as `INST_RETIRED.ANY_P`, a counter-mask event such as `ARITH.DIV`, a branch event such as `BR_MISP_RETIRED.ALL_BRANCHES`, and a uop event such as `UOPS_EXECUTED.PORT015`.
