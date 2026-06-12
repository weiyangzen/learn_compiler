# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/pipeline.json

## Purpose

`pipeline.json` defines Broadwell-DE PMU events for branch execution/retirement, clocks, cycle activity, instruction retirement, machine clears, stalls, scheduler/ROB state, uop issue/execution/retirement, and execution port utilization. It is the broadest core pipeline event catalog in the Broadwell-DE directory and supplies many operands for top-down metrics.

## Important APIs and Data Structures

- The file is a JSON array of 137 event objects.
- Standard fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- Semantic modifiers include `CounterMask`, `AnyThread`, `EdgeDetect`, `Invert`, `PEBS`, and `Errata`.
- Major families include `ARITH`, `BR_INST_EXEC`, `BR_INST_RETIRED`, `BR_MISP_EXEC`, `BR_MISP_RETIRED`, `CPU_CLK_THREAD_UNHALTED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `INST_RETIRED`, `INT_MISC`, `LD_BLOCKS`, `LSD`, `MACHINE_CLEARS`, `RESOURCE_STALLS`, `RS_EVENTS`, `UOPS_DISPATCHED_PORT`, `UOPS_EXECUTED`, `UOPS_EXECUTED_PORT`, `UOPS_ISSUED`, and `UOPS_RETIRED`.
- Port events expose per-port execution pressure for ports 0 through 7, including core-wide variants.

## Control Flow

This file is a declarative event source. Perf compiles its JSON records into PMU event tables and later resolves event names into hardware programming attributes. The diagnostic flow supported by the data starts with top-down slot accounting and then narrows into branch speculation, bad speculation recovery, backend stalls, resource stalls, execution port pressure, divider activity, machine clears, and retirement behavior.

Many entries are not simple occurrence counters. `CounterMask`, `Invert`, `EdgeDetect`, and `AnyThread` convert some events into cycle predicates, threshold counts, edge counts, or physical-core-wide observations. PEBS-marked retired branch/uop events may also be usable for precise sampling when hardware and kernel support are present.

## Dependencies

The definitions depend on Intel Broadwell-DE PMU encodings, perf's x86 event parser, counter mask/inversion/edge/any-thread support, PEBS support, and generic core counter capacity from `counter.json`. The derived metrics in `bdwde-metrics.json` rely heavily on this file for `tma_retiring`, `tma_bad_speculation`, `tma_backend_bound`, `tma_ports_utilization`, branch metrics, instruction mix, clock normalization, and pipeline information metrics.

## Integration Points

Pipeline events are exposed directly to `perf stat` and `perf record`, and they are central to `perf stat -M` top-down analysis. They integrate with frontend, cache, memory, and floating-point files by providing the slot, cycle, branch, uop, and port context needed to interpret those narrower event domains. Clock and instruction-retired events also anchor IPC, CPI, utilization, and throughput calculations.

## Risks

This file has high blast radius because many metrics depend on it. Risks include incorrect event encodings, stale errata handling, and incorrect semantic modifiers that turn cycle events into raw counts or change thread/core scope. Branch and uop events can be speculative or retired depending on family, so mixing them in formulas requires care. Port utilization is sensitive to SMT and scheduler behavior, and any-thread variants can double count relative to thread-scoped metrics if used incorrectly.

## Test and Build Signals

Build signals include JSON validity and successful PMU table generation. Runtime signals include `perf list` showing pipeline event families; direct measurements of representative events such as `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `UOPS_RETIRED.RETIRE_SLOTS`, `CYCLE_ACTIVITY.STALLS_TOTAL`, and `UOPS_EXECUTED_PORT.PORT_0`; and successful resolution of top-down metrics. Known branch-heavy, divider-heavy, port-saturating, and stall-heavy microbenchmarks should move the expected event families and derived metrics in consistent directions.
