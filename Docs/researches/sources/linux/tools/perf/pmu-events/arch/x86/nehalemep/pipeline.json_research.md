# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemep/pipeline.json

## Purpose

`pipeline.json` defines 109 Nehalem EP core pipeline events for perf. It covers arithmetic unit activity, branch decode/execution/retirement, branch misprediction classes, machine clears, instruction and uop retirement, resource stalls, RAT stalls, loop stream detector behavior, and unhalted clock counters.

The file is the Nehalem EP event source for pipeline throughput, branch behavior, and front/back-end stall analysis.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Most entries use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`. Some entries add `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, or `PEBS`.

Important event families include `ARITH`, `BR_INST_EXEC`, `BR_MISP_EXEC`, `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `INST_RETIRED`, `UOPS_EXECUTED`, `UOPS_ISSUED`, `UOPS_RETIRED`, `RESOURCE_STALLS`, `RAT_STALLS`, `ILD_STALL`, `MACHINE_CLEARS`, and `SSEX_UOPS_RETIRED`.

The table uses both programmable counter lists such as `0,1,2,3` or `0,1` and fixed counter bindings for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, and `CPU_CLK_UNHALTED.REF`.

## Control Flow

There is no executable control flow in the JSON. Perf's pmu-events generator reads each dictionary and emits a named event alias. At runtime, selecting an alias programs the listed event code and unit mask on a compatible programmable or fixed counter.

Entries with `CounterMask`, `EdgeDetect`, and `Invert` alter the hardware event-selection semantics. Entries with `PEBS` expose precise sampling support for eligible retired or uop events.

## Dependencies

The file depends on the Nehalem EP architectural event encodings and the core PMU counter model. It also depends on perf's parser preserving optional fields such as `AnyThread`, `CounterMask`, `EdgeDetect`, `Invert`, and `PEBS`.

The file complements the Nehalem EP frontend, cache, memory, floating-point, and virtual-memory tables. Derived metrics often depend on stable denominator events such as `INST_RETIRED.ANY`, `INST_RETIRED.ANY_P`, `CPU_CLK_UNHALTED.THREAD`, and `UOPS_RETIRED.ANY`.

## Integration Points

The aliases appear in `perf list`, `perf stat`, and sampling commands for Nehalem EP systems. Branch and misprediction entries integrate with branch-rate investigations, while clock and instruction-retired entries provide normalization for most performance studies.

The pipeline table also connects with precise sampling workflows through PEBS-marked events such as retired instructions, retired branches, retired branch mispredictions, and selected retired SSE/MMX/uop events.

## Risks

Many entries differ only by unit mask, branch class, or retirement stage. A wrong mask can silently count a related but different condition.

Fixed-counter bindings must remain accurate because perf may schedule those events differently from generic programmable events. PEBS annotations also need care: incorrect precision metadata can make sampling results misleading even when counting still works.

Base events such as cycles, instructions, and uops are frequently used as denominators. Any encoding error in these entries has a broad downstream effect on derived analysis.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemep/pipeline.json` reports 109 entries.
- The JSON validates as an array and every object has an `EventName`.
- Expected families include `BR_INST_EXEC`, `BR_MISP_EXEC`, `CPU_CLK_UNHALTED`, `INST_RETIRED`, `UOPS_EXECUTED`, `UOPS_ISSUED`, and `UOPS_RETIRED`.
- Fixed counter entries are present for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, and `CPU_CLK_UNHALTED.REF`.
- Perf generation should preserve PEBS and edge/counter-mask fields and expose representative aliases through `perf list`.
