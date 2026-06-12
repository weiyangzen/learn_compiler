# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/pipeline.json

## Purpose

This JSON file defines Tiger Lake pipeline, retirement, branch, execution-port, uop, stall, assist, and top-down slot events for perf. It is the broadest core execution event table in this work item.

## Important APIs and Data Structures

The file is an array of 96 event records. Key fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Major families include `ARITH`, `ASSISTS`, `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `EXE_ACTIVITY`, `INST_RETIRED`, `INT_MISC`, `LD_BLOCKS`, `LSD`, `MACHINE_CLEARS`, `RESOURCE_STALLS`, `RS_EVENTS`, `TOPDOWN`, `UOPS_DECODED`, `UOPS_DISPATCHED`, `UOPS_EXECUTED`, `UOPS_ISSUED`, and `UOPS_RETIRED`.

## Control Flow

Perf maps each named pipeline event to raw core PMU selectors. Basic retire and branch events use event code plus umask. Cycle and threshold events use counter masks, inversion, or edge detection to count cycles under specific conditions. Top-down events expose slot categories that higher-level metrics combine into frontend/backend/retiring/bad-speculation views.

## Dependencies

The definitions depend on Tiger Lake core PMU encodings, top-down slot support, and perf's handling of counter masks, edge detection, inversion, and fixed/reference cycle events. The eligible counter ranges depend on `counter.json`, especially for generic counters `0..7`.

## Integration Points

This file underpins perf pipeline analysis and top-down metric calculation. It integrates with frontend events for fetch/decode bottlenecks, cache/memory events for load-bound stalls, floating-point events for arithmetic throughput, and metric groups such as `Pipeline`, `Retire`, `BadSpec`, `Backend`, `PortsUtil`, and `TopdownL*`.

## Risks

Several events share selectors and differ only by mask or threshold attributes, so small metadata errors can change semantics. Branch retired and branch mispredicted families overlap by branch type and must be paired carefully for rates. Top-down slot events are meaningful mainly as ratios in a consistent measurement group; multiplexing can distort them. Some cycle events count distributed or reference cycles rather than straightforward thread core cycles.

## Test/Build Signals

Build validation should preserve all 96 records, including threshold attributes. Runtime signals include branch microbenchmarks affecting `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*`, divide-heavy code increasing `ARITH.*DIVIDER_ACTIVE`, memory-stall workloads increasing `CYCLE_ACTIVITY.*`, and `perf stat` top-down metrics producing coherent slot percentages.
