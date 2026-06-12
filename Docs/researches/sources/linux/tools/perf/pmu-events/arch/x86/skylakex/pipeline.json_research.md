# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/pipeline.json

## Purpose

`pipeline.json` is the SkylakeX core PMU event catalog for general pipeline behavior: arithmetic divider activity, branch retirement and misprediction, clock and instruction fixed counters, cycle activity, execution-port utilization, decode stalls, retirement, recovery, load blocking, loop stream detector activity, machine clears, resource stalls, reservation-station state, dispatched/executed/issued/retired uops, and assists.

## Important APIs and Data Structures

The file is a JSON array of 102 event objects. Its main event families are:

- Branch events: `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, and `BR_MISP_RETIRED.*`.
- Clock and instruction events: `CPU_CLK_THREAD_UNHALTED.*`, `CPU_CLK_UNHALTED.*`, and `INST_RETIRED.*`, including fixed-counter aliases `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, and `CPU_CLK_UNHALTED.REF_TSC`.
- Pipeline pressure events: `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, and `PARTIAL_RAT_STALLS.SCOREBOARD`.
- Front/pipeline overlap events: `ILD_STALL.LCP`, `LSD.*`, `INT_MISC.*`, and `MACHINE_CLEARS.*`.
- Uop accounting events: `UOPS_DISPATCHED_PORT.PORT_0` through `PORT_7`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`.
- Load-blocking and prefetch events: `LD_BLOCKS.*`, `LD_BLOCKS_PARTIAL.ADDRESS_ALIAS`, and `LOAD_HIT_PRE.SW_PF`.

The data structure uses standard fields plus modifiers:

- `EventCode`, `UMask`, and `Counter` encode raw event selection and counter placement.
- `CounterMask` appears on 29 events to express cycle thresholds or occupancy predicates.
- `EdgeDetect` appears on transition-counting events such as `CPU_CLK_UNHALTED.RING0_TRANS`, `INT_MISC.CLEARS_COUNT`, and `MACHINE_CLEARS.COUNT`.
- `Invert` appears on stall/no-uop predicates such as `UOPS_EXECUTED.CORE_CYCLES_NONE` and `UOPS_RETIRED.STALL_CYCLES`.
- `AnyThread` marks aliases that count activity from either sibling thread on a physical core.
- `PEBS` appears on 14 precise-capable retired branch or instruction events.
- `Errata` marks branch retired events with `SKL091` and selected `INST_RETIRED.*` events with `SKL091, SKL044`.

## Control Flow

The file is declarative. Perf's use of it follows this flow:

1. The SkylakeX event map parser reads each event object.
2. Fixed-counter aliases are routed to their dedicated counters, while programmable aliases use counters 0 through 3.
3. Counter-mask, edge-detect, invert, and any-thread fields are translated into PMU attribute bits.
4. PEBS-capable retirement events can be selected for precise sampling where supported.
5. Counts and samples feed direct pipeline investigation and top-down metrics for retiring, bad speculation, backend bound, ports utilization, branch misprediction, machine clears, and resource stalls.

The event families mirror the pipeline: fetch/decode overlap signals, speculation and branch signals, allocation/issue/execute/retire uop accounting, backend resource waits, and fixed reference counters for normalization.

## Dependencies

The file depends on SkylakeX raw PMU encodings and fixed-counter semantics. It also depends on perf handling aliases with missing `EventCode` for fixed counters where appropriate, `AnyThread` scheduling flags, PEBS precision levels, and errata metadata. Branch and instruction retired events depend on documented errata interpretation, especially `SKL091` and `SKL044`.

Metric formulas can depend heavily on this file because top-down analysis requires normalization events (`CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `UOPS_RETIRED.RETIRE_SLOTS`) and category signals (`BR_MISP_RETIRED.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `UOPS_EXECUTED.*`, `EXE_ACTIVITY.*`, and port-dispatch events).

## Integration Points

`pipeline.json` is a central integration point for SkylakeX perf metrics. It provides the fixed counters and broad pipeline aliases that metric expressions combine with topic-specific events from front-end, memory, cache, and floating-point files. User-visible integrations include `perf stat` ratios, PEBS sampling for precise branch/instruction retirement events, branch-miss diagnostics, port-utilization views, and top-down metric group output.

It also overlaps semantically with `frontend.json` through `ILD_STALL.LCP`/`DECODE.LCP`, and with `memory.json` through `CYCLE_ACTIVITY.*` and machine-clear/load-blocking signals.

## Risks

Counter modifier errors are the largest risk: `CounterMask`, `Invert`, and `EdgeDetect` change the predicate being measured without changing the alias name. Fixed-counter aliases must remain on the correct dedicated counters or metrics using them as denominators will be wrong. Any-thread aliases can double-count or change scope if used where thread-local counts are expected. Errata-marked branch and instruction events require caution in tests and interpretation. Several aliases are documented as precise or non-precise variants of related events, so removing apparent duplication could break users who request a specific sampling behavior.

## Test and Build Signals

Validation should confirm valid JSON and 102 event objects. Structural checks should preserve the four fixed-counter aliases, 14 PEBS-tagged events, 29 counter-mask events, and the `SKL091`/`SKL044` errata markers. Perf generation should expose branch, clock, instruction, cycle-activity, execution, resource-stall, LSD, machine-clear, port, and uop aliases for SkylakeX. Runtime sanity checks on compatible hardware should verify that fixed counters work as denominators and that programmable aliases with edge, invert, any-thread, and counter-mask modifiers can be scheduled.
