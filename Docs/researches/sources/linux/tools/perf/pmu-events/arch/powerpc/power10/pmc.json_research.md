# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/pmc.json

## Purpose

This file defines 42 Power10 raw perf events centered on processor cycles, instruction completion, run-latch state, PMC overflow/saved/rewind behavior, privilege-state accounting, marked start probes, threshold events, and external interrupts. These are foundational counters for direct perf collection and for derived metrics in the Power10 metric catalog.

## Important APIs/Data Structures

The file is a JSON array of event objects with `EventCode`, `EventName`, and `BriefDescription`. Important base events include `PM_CYC`, `PM_INST_CMPL`, `PM_RUN_CYC`, `PM_RUN_INST_CMPL`, `PM_INST_FIN`, and `PM_RUN_LATCH_ANY_THREAD_CYC`.

Other important families are:

- PMC management: `PM_PMC1_OVERFLOW`, `PM_PMC2_OVERFLOW`, `PM_PMC3_OVERFLOW`, `PM_PMC4_OVERFLOW`, saved events, rewind events, and held-cycle events.
- Execution context: `PM_HYPERVISOR_CYC`, `PM_HYPERVISOR_INST_CMPL`, `PM_ULTRAVISOR_CYC`, `PM_ULTRAVISOR_INST_CMPL`, `PM_PRIVILEGED_CYC`, and `PM_PRIVILEGED_INST_CMPL`.
- Run state: `PM_RUN_CYC_ST_MODE`, `PM_RUN_CYC_SMT2_MODE`, `PM_RUN_CYC_SMT4_MODE`, `PM_RUN_LATCH_ALL_THREADS_CYC`, and `PM_RUN_LATCH_ANY_THREAD_CYC`.
- Thresholds: `PM_THRESH_MET` and `PM_THRESH_EXC_*` for multiple threshold values.

## Control Flow

The file is declarative. Perf registers each `EventName` as an alias for the associated Power10 PMU event code. The base counters then flow into metric expressions. For example, CPI and IPC metrics depend on `PM_CYC`, `PM_INST_CMPL`, `PM_RUN_CYC`, and `PM_RUN_INST_CMPL`; run-cycle percentages depend on run-latch counters; and instruction mix metrics depend on completed or finished instruction counts.

## Dependencies

The file depends on correct PMU event-code interpretation for Power10 PMC-related events. It also supplies essential raw events for `metrics.json`, making it a dependency for most general metrics. Privilege-state descriptions depend on MSR state semantics encoded in the event definitions.

## Integration Points

This file is a core integration point for perf's Power10 event namespace. It anchors high-level metrics such as `IPC`, `RUN_IPC`, `RUN_CPI`, `CYCLES_PER_INSTRUCTION`, `RUN_CYCLES_RATE`, and per-instruction ratios. It also exposes low-level PMC diagnostic events useful when validating counter behavior, overflow behavior, and speculative counter handling.

## Risks

Because these counters are denominators for many metrics, incorrect definitions have broad blast radius. If `PM_RUN_INST_CMPL`, `PM_RUN_CYC`, `PM_CYC`, or `PM_INST_CMPL` is unavailable or misencoded, many formulas fail or become misleading. The PMC rewind/saved/overflow names are similar and can be confused in manual maintenance. State-specific counters also require correct interpretation of hypervisor, ultravisor, and privileged modes.

## Test/Build Signals

Validation should confirm JSON parsing and alias generation for all 42 events. Metric validation should ensure that the Power10 derived metrics can resolve base counters from this file. Runtime smoke tests should verify that `PM_CYC`, `PM_INST_CMPL`, `PM_RUN_CYC`, and `PM_RUN_INST_CMPL` produce plausible values during a simple workload and that privilege-state events are at least recognized by perf.
