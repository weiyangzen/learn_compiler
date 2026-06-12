# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z17/transaction.json

## Purpose
This file defines derived z17 perf metrics rather than raw PMU events. The metrics summarize transactional execution, CPI, problem-state instruction ratio, cache sourcing percentages, memory sourcing, finite-cache CPI, estimated instruction complexity, and TLB cost.

## Important APIs/Data Structures
The file contains 14 metric objects with `MetricName`, `MetricExpr`, and `BriefDescription`. Metric names include `transaction`, `cpi`, `prbstate`, `l1mp`, `l2p`, `l3p`, `l4lp`, `l4rp`, `memp`, `finite_cpi`, `est_cpi`, `scpl1m`, `tlb_percent`, and `tlb_miss`. Expressions use perf's metric language, arithmetic operators, and `has_event(...)` guards.

## Control Flow
The control flow is expressed inside `MetricExpr`. Each metric is evaluated by perf only after the referenced events are collected or resolved. Most expressions use `if has_event(NAME) else 0` so the metric evaluates to zero when the relevant z17 event is unavailable. The cache-sourcing metrics divide families of directory-write source counters by total L1 directory writes.

## Dependencies
The metrics depend on z17 raw event aliases from the basic and extended CPU-M-CF files. Examples include `CPU_CYCLES`, `INSTRUCTIONS`, `PROBLEM_STATE_INSTRUCTIONS`, `L1I_DIR_WRITES`, `L1D_DIR_WRITES`, `TX_C_TEND`, `TX_NC_TEND`, `TX_NC_TABORT`, `TX_C_TABORT_SPECIAL`, `DCW_*`, `ICW_*`, `IDCW_*`, `DTLB2_*`, `ITLB2_*`, and `L1C_TLB2_MISSES`.

## Integration Points
These metrics integrate with perf's metric display path, commonly through `perf stat -M`. They provide higher-level z17 analysis on top of the event aliases defined in nearby JSON files. The `has_event` guards make the file more tolerant of partial event availability across model variants.

## Risks
Several expressions divide by runtime counter values, so zero denominators remain a risk even when `has_event` succeeds. Renaming any referenced raw event breaks metric resolution. Long cache-sourcing expressions are vulnerable to omission or accidental inclusion of the wrong source class. The `transaction` metric is guarded only by `TX_C_TEND`, although it references multiple transaction events.

## Test/Build Signals
Useful checks include JSON validation, perf metric parser validation, and generated-table builds. Metric tests should verify that every event name inside each expression resolves for z17 and that guarded fallback expressions parse correctly. Runtime testing should include workloads with nonzero instruction counts and nonzero L1 directory writes to expose denominator behavior.
