# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/pipeline.json

## Purpose

`pipeline.json` is the Broadwell core PMU event table for frontend, backend, branch, execution-port, retirement, stall, and cycle-accounting pipeline events. It defines 137 event aliases used by perf to analyze instruction flow through the core pipeline.

The file is central to Broadwell top-down and low-level pipeline analysis. It covers branch execution and misprediction, unhalted cycles, reservation-station and reorder-buffer behavior, machine clears, resource stalls, loop stream detector delivery, uop issue/execute/retire activity, and port utilization.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.

Important event families include:

- branch events: `BR_INST_EXEC.*`, `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, and `BR_MISP_RETIRED.*`;
- cycle events: `CPU_CLK_UNHALTED.*`, `CPU_CLK_THREAD_UNHALTED.*`, and `CYCLE_ACTIVITY.*`;
- frontend and delivery events: `ILD_STALL.LCP`, `LSD.*`, and `RS_EVENTS.*`;
- execution and backend pressure events: `UOPS_EXECUTED.*`, `UOPS_EXECUTED_PORT.*`, `UOPS_DISPATCHED_PORT.*`, `RESOURCE_STALLS.*`, and `LD_BLOCKS.*`;
- retirement and recovery events: `INST_RETIRED.*`, `UOPS_RETIRED.*`, `MACHINE_CLEARS.*`, `INT_MISC.*`, and `OTHER_ASSISTS.ANY_WB_ASSIST`.

Optional fields are semantically important. The file contains 32 `CounterMask` entries, 13 `AnyThread` entries, 13 `PEBS` entries, 6 `Invert` entries, 2 `EdgeDetect` entries, and 4 errata annotations.

## Control Flow

There is no executable control flow. The data is consumed by perf's pmu-events build and runtime alias resolution.

Runtime behavior follows the standard event path:

1. Perf resolves a selected `EventName` to a Broadwell PMU encoding.
2. Perf programs `EventCode`, `UMask`, and optional qualifiers such as `CounterMask`, `Invert`, `EdgeDetect`, and `AnyThread`.
3. Precise events marked with `PEBS` can participate in precise sampling where supported.
4. Counts are reported directly or used by metric expressions for top-down and pipeline bottleneck calculations.

## Dependencies

The file depends on Broadwell core PMU support for the listed event encodings and on perf's event parser preserving hardware qualifiers.

Notable dependencies include:

- branch-retired PEBS behavior for `BR_INST_RETIRED.*_PEBS` entries;
- architectural and Broadwell-specific instruction-retired events, including errata-marked `INST_RETIRED.ANY_P` and `INST_RETIRED.PREC_DIST`;
- cycle activity events that rely on `CounterMask` and sometimes `Invert` to represent stall or occupancy conditions;
- `AnyThread` encodings for per-core rather than per-thread interpretations.

## Integration Points

This file integrates with Broadwell top-down metrics, pipeline metrics, branch metrics, and manual `perf stat`/`perf record` workflows. Metric formulas elsewhere can use these aliases to compute frontend bound, backend bound, bad speculation, retiring, port pressure, branch-mispredict, and resource-stall ratios.

The port events are an important integration point with execution-unit analysis. `UOPS_EXECUTED_PORT.*` and `UOPS_DISPATCHED_PORT.*` expose per-port activity used to diagnose ALU, load/store, branch, and vector pressure.

The cycle and uop events are also used as denominators. Name or qualifier drift can therefore affect many derived metrics, not just direct event users.

## Risks

Qualifier mistakes are the primary risk. `CounterMask`, `Invert`, `EdgeDetect`, and `AnyThread` fields encode conditions such as cycles above or below a threshold, edge counts, and per-core aggregation. A syntactically valid but wrong qualifier can silently invert a metric's meaning.

Errata-marked events require careful interpretation: `BR_INST_RETIRED.ALL_BRANCHES_PEBS` and `BR_INST_RETIRED.FAR_BRANCH` reference `BDW98`; `INST_RETIRED.ANY_P` references `BDM61`; `INST_RETIRED.PREC_DIST` references `BDM11, BDM55`.

Some event families look similar but differ in speculation point or retirement point, such as `BR_INST_EXEC` versus `BR_INST_RETIRED` and `BR_MISP_EXEC` versus `BR_MISP_RETIRED`. Mixing them in metrics can produce plausible but wrong ratios.

## Test and Build Signals

Useful validation signals include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/broadwell/pipeline.json` reports 137 entries.
- Key coverage includes 94 `PublicDescription` entries, 32 `CounterMask` entries, 13 `AnyThread` entries, 13 `PEBS` entries, 6 `Invert` entries, 2 `EdgeDetect` entries, and 4 `Errata` entries.
- Perf event-table generation should parse the file without duplicate aliases or qualifier errors.
- Runtime smoke tests on Broadwell should resolve representative aliases such as `CPU_CLK_UNHALTED.THREAD`, `CYCLE_ACTIVITY.STALLS_L2_PENDING`, `UOPS_EXECUTED_PORT.PORT_0`, `BR_MISP_RETIRED.ALL_BRANCHES`, and `INST_RETIRED.PREC_DIST`.
