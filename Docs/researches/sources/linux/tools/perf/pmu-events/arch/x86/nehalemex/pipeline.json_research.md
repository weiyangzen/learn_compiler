# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/pipeline.json

## Purpose

`pipeline.json` defines 109 Nehalem EX core pipeline events for perf. It covers arithmetic unit activity, branch decode/execution/retirement, branch misprediction classes, instruction and uop retirement, machine clears, loop stream detector activity, resource stalls, RAT stalls, and unhalted clock counters.

The file is the Nehalem EX source for pipeline throughput, branch behavior, retirement, and stall analysis.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Common fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`; optional fields include `AnyThread`, `CounterMask`, `EdgeDetect`, `Invert`, and `PEBS`.

Important families include `ARITH`, `BACLEAR`, `BPU_CLEARS`, `BR_INST_EXEC`, `BR_MISP_EXEC`, `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `ILD_STALL`, `INST_RETIRED`, `LSD`, `MACHINE_CLEARS`, `RAT_STALLS`, `RESOURCE_STALLS`, `SSEX_UOPS_RETIRED`, `UOPS_DECODED`, `UOPS_EXECUTED`, `UOPS_ISSUED`, and `UOPS_RETIRED`.

The table includes generic programmable events, narrower `0,1` counter events, and fixed-counter bindings for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, and `CPU_CLK_UNHALTED.REF`.

## Control Flow

The JSON has no executable control flow. Perf's pmu-events generator turns each dictionary into a Nehalem EX event alias. Runtime collection programs the event selector, unit mask, and any optional counter-mask or edge-detect semantics.

PEBS-marked entries support precise sampling for specific retired instruction, branch, and uop events.

## Dependencies

The file depends on Nehalem EX core PMU encodings and fixed-counter conventions. It also depends on perf preserving optional fields such as `AnyThread`, `CounterMask`, `EdgeDetect`, `Invert`, and `PEBS`.

It complements the Nehalem EX frontend file for decode-specific questions and the cache/memory files for downstream data-movement bottlenecks. Clock, instruction, and uop events in this file are common denominators for higher-level metrics.

## Integration Points

The aliases integrate with `perf list`, `perf stat`, and sampling workflows on Nehalem EX hardware. Branch execution and misprediction events support branch-rate analysis; `RESOURCE_STALLS.*` and `RAT_STALLS.*` support bottleneck analysis; `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, and `UOPS_RETIRED.*` support normalization.

The PEBS entries are integration points for precise attribution of retired instructions, retired branches, retired mispredicted calls, and selected retired SSE/MMX/uop classes.

## Risks

The file has many close variants with shared event codes and different masks. Mislabeling a mask can make a branch type, stall cause, or uop class count the wrong condition while still producing valid-looking numbers.

Fixed-counter entries must remain distinguished from programmable aliases. Optional fields such as edge detection and invert on arithmetic/divide events are also semantically important and should not be dropped.

Because cycles, retired instructions, and retired uops are common denominators, errors in those base aliases can affect many analyses.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/pipeline.json` reports 109 entries.
- Expected families include `BR_INST_EXEC`, `BR_MISP_EXEC`, `CPU_CLK_UNHALTED`, `INST_RETIRED`, `RESOURCE_STALLS`, `UOPS_EXECUTED`, and `UOPS_RETIRED`.
- Fixed counter entries exist for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, and `CPU_CLK_UNHALTED.REF`.
- PEBS metadata is present on retired branch, retired instruction, and selected retired uop events.
- Perf generation should preserve optional counter-mask, edge-detect, invert, any-thread, and PEBS fields.
