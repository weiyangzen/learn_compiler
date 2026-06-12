# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/pipeline.json

## Purpose

This file defines 95 Ice Lake PMU events for core pipeline behavior. It covers arithmetic divider use, assists, retired and mispredicted branches, unhalted clock variants, cycle activity, execution stalls, interrupt handling, instruction retirement, machine clears, resource stalls, scheduler/RS signals, and uop dispatch/execution/issue/retirement accounting.

## Important APIs/Data Structures

The top-level structure is a JSON array of event records. Common keys include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Some records add `CounterMask`, `Invert`, and `EdgeDetect`; fixed-counter events such as `CPU_CLK_UNHALTED.REF_TSC` and `CPU_CLK_UNHALTED.THREAD` use `Counter` strings like `Fixed counter 2` and omit ordinary programmable `EventCode` data.

Representative families are `ARITH.*`, `ASSISTS.ANY`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `HW_INTERRUPTS.*`, `INST_RETIRED.*`, `INT_MISC.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, `UOPS_DISPATCHED.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`.

## Control Flow

Perf reads the array, registers each event name, and encodes selected events into PMU programming fields. Events that use counter masks and invert flags count thresholded cycles or stall conditions, while fixed-counter records route to architectural fixed counters rather than general-purpose counters. The data ordering has no runtime branch semantics, but related families are grouped for maintenance and generated output stability.

## Dependencies

The file depends on Ice Lake core PMU event encodings and on perf support for fixed counters, counter masks, edge detection, and inverted comparisons. `icl-metrics.json` depends heavily on these events for Top-down metrics: branch metrics use `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*`, backend/core metrics use `UOPS_*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, and `ARITH.*`, and bad-speculation metrics use `MACHINE_CLEARS.*` and `INT_MISC.*`.

## Integration Points

These records are central to `perf stat` and metric formulas on Ice Lake. They feed high-level groups such as `Pipeline`, `Branches`, `BadSpec`, `Cor`, `Compute`, `PortsUtil`, `Retire`, `MachineClears`, and many `tma_*_group` categories. The fixed clock and instruction events are also baseline denominators for ratios and top-down slot calculations.

## Risks

This file has many shared event codes separated only by umask, counter mask, invert, or counter type. Incorrectly normalizing records could break branch subtypes, cycle thresholds, or fixed-counter behavior. Some event names omit `UMask` where the base event encoding is implied, so validators must not require every record to have identical keys. Counter constraints differ across records and can affect whether metric groups schedule successfully.

## Test/Build Signals

`jq` parses the file successfully as a 95-entry array. Strong tests include PMU table generation, lookup of fixed-counter and programmable-counter events, and metric-expression checks for formulas referencing `BR_*`, `CPU_CLK_UNHALTED.*`, `UOPS_*`, and `RESOURCE_STALLS.*`. Runtime smoke tests should include one branch event, one fixed counter event, one uop event, and one thresholded stall/cycle event.
