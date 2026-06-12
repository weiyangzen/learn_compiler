# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/pipeline.json

## Purpose

`pipeline.json` is the main Rocket Lake core pipeline PMU event catalog. It defines 95 event records covering arithmetic divider activity, assists, retired branches and branch mispredicts, unhalted clocks, cycle activity stalls, execution port utilization, instruction retirement, machine clears, topdown slots, and uop dispatch/execute/issue/retire behavior.

The file provides the raw event aliases used by perf for direct pipeline analysis and by higher-level Rocket Lake TMA metrics in `rkl-metrics.json`.

## Important APIs and Data Structures

The file is a JSON array of PMU event dictionaries. Common fields are `EventName`, `BriefDescription`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and optional `PublicDescription`.

Important optional fields include:

- `CounterMask`: used by qualified-cycle events such as divider-active cycles, cycle activity stalls, execution-port utilization, and uop threshold events.
- `EdgeDetect`: used by edge-counting records such as `INT_MISC.CLEARS_COUNT`, `MACHINE_CLEARS.COUNT`, and `RS_EVENTS.EMPTY_END`.
- `Invert`: used by stall-cycle and empty-end events where the mask condition is inverted.
- Fixed counter markers: `CPU_CLK_UNHALTED.REF_TSC`, `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, `INST_RETIRED.PREC_DIST`, and `TOPDOWN.SLOTS` use fixed counters rather than ordinary programmable counters.

Major event families include `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `EXE_ACTIVITY`, `INST_RETIRED`, `INT_MISC`, `TOPDOWN`, `UOPS_DISPATCHED`, `UOPS_EXECUTED`, `UOPS_ISSUED`, and `UOPS_RETIRED`.

## Control Flow

There is no procedural control flow in the JSON file. Perf consumes it through a table-generation and runtime alias-resolution flow:

1. The JSON parser validates and loads each event dictionary.
2. Generation code turns the records into Rocket Lake event aliases.
3. Users or metrics request aliases by `EventName`.
4. Perf maps the selected aliases to raw event code, umask, counter constraints, counter masks, edge detection, inversion, and fixed-counter usage.
5. Counts are reported directly or fed into derived metrics.

Several event families form analysis chains. For example, branch retired and branch mispredict events feed bad-speculation metrics, `CPU_CLK_UNHALTED` and `INST_RETIRED` provide denominator and throughput signals, and `UOPS_*` events feed topdown and execution-port utilization analysis.

## Dependencies

The file depends on Rocket Lake core PMU encodings and on perf's x86 PMU event schema. It also depends on perf handling of fixed counters, edge-detect qualifiers, inverted counter masks, and programmable counter constraints.

It is tightly coupled to `rkl-metrics.json`, which references many aliases from this file, including `ASSISTS.ANY`, `BR_INST_RETIRED.ALL_BRANCHES`, `BR_MISP_RETIRED.ALL_BRANCHES`, `CPU_CLK_UNHALTED.THREAD`, `INT_MISC.CLEARS_COUNT`, `TOPDOWN.SLOTS`, and many `UOPS_*` events.

## Integration Points

The file integrates with `perf list` and direct `perf stat` or `perf record` event selection. It is also a core dependency for Rocket Lake Topdown Microarchitecture Analysis metrics, instruction mix metrics, bad speculation metrics, frontend/backend bottleneck metrics, and system utilization metrics.

Fixed-counter records integrate with architectural counter handling, while `TOPDOWN.SLOTS` integrates with topdown-specific fixed counter support. The port-dispatch records integrate with execution-port utilization metrics such as ALU, load, and store operation utilization.

## Risks

A small field error can change event meaning substantially. `CounterMask`, `Invert`, and `EdgeDetect` are especially risky because they alter whether an event counts occurrences, cycles meeting a threshold, or cycles not meeting a threshold.

Fixed-counter records must not be treated as ordinary programmable events. Misclassifying fixed counters can break scheduling or make generated aliases collect the wrong hardware source.

Metric compatibility is another risk. Many metric expressions reference these event names exactly, so renaming or removing an alias can break metric evaluation even when the raw hardware event still exists.

## Test and Build Signals

Useful validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/pipeline.json` succeeds.
- The file contains 95 records.
- Five records use fixed counters: `CPU_CLK_UNHALTED.REF_TSC`, `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, `INST_RETIRED.PREC_DIST`, and `TOPDOWN.SLOTS`.
- Twenty-nine records use `CounterMask`, three use `EdgeDetect`, and six use `Invert`.
- Representative aliases should appear after PMU event generation: `BR_MISP_RETIRED.ALL_BRANCHES`, `CYCLE_ACTIVITY.STALLS_TOTAL`, `TOPDOWN.SLOTS`, `UOPS_DISPATCHED.PORT_0`, and `UOPS_RETIRED.SLOTS`.
