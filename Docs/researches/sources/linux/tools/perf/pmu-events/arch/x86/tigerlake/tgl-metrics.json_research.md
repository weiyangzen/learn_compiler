# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/tgl-metrics.json

## Purpose

`tgl-metrics.json` is the Tiger Lake derived-metric catalog for `perf` PMU events. It does not define raw hardware events directly; instead, it defines 243 named metric expressions that combine core events, uncore events, MSR counters, constants, and other metrics into user-facing measurements for power residency, SMI activity, Top-Down Microarchitecture Analysis (TMA), memory behavior, frontend/backend bottlenecks, instruction mix, floating-point usage, system utilization, and TSX transactions.

## Important APIs/Data Structures

Each array entry is a metric descriptor consumed as structured data by the perf PMU event tooling. Important fields are:

- `MetricName`: stable identifier exposed to users and referenced by other metric expressions, for example `tma_backend_bound`, `tma_memory_bound`, `tma_info_system_dram_bw_use`, and `tsx_transactional_cycles`.
- `MetricExpr`: perf expression language string. Expressions use raw event names, escaped PMU event names such as `cstate_pkg@c10\\-residency@`, MSR aliases such as `msr@tsc@`, formulas, conditionals, constants like `#num_dies`, and references to other metrics.
- `MetricGroup`: semicolon-separated grouping taxonomy used by `perf list` and metric selection. The file heavily uses `TopdownL1` through `TopdownL6`, `tma_*_group`, `Mem`, `MemoryBW`, `MemoryTLB`, `Frontend`, `Backend`, `HPC`, `SoC`, `Power`, `smi`, and `transaction`.
- `ScaleUnit`: optional presentation scaling, commonly `100%`, plus units such as cycles per transaction/elision.
- `MetricThreshold`: optional alert condition. 151 entries define threshold expressions that depend on the same metric graph.
- `PublicDescription`, `DefaultMetricgroupName`, `MetricConstraint`, and `MetricgroupNoGroup`: optional metadata for descriptions, default grouping, scheduling constraints, and group display behavior.

The file is dominated by 227 `tma_*` metrics, with smaller groups for C-state residency, uncore frequency, SMI counters, and TSX metrics.

## Control Flow

The data flow is declarative. Perf loads the Tiger Lake event table, parses each `MetricExpr`, resolves event and metric references, schedules the required counters, evaluates expressions over measured counter values, scales the result, and applies threshold metadata for reporting.

The metric dependency graph is layered. Top-level TMA metrics such as retiring, frontend bound, backend bound, and bad speculation feed lower-level groups for fetch bandwidth/latency, memory bound, core bound, branch resteers, machine clears, ports utilization, cache/memory latency, TLB misses, and store/load subcategories. `tma_info_*` metrics provide supporting ratios and system summaries that are reused by human-facing reports. Power and TSX metrics are simpler leaf formulas over MSR or transaction-related events.

## Dependencies

The metrics depend on Tiger Lake PMU event names present in the architecture event set, MSR PMUs, cstate PMUs, and uncore/free-running counters. Several expressions reference runtime variables such as `duration_time`, `#num_dies`, and CPU/thread topology values. Cross-metric references make this file dependent on internal consistency of `MetricName` values inside the same JSON array.

## Integration Points

This file integrates with `perf list`, `perf stat -M`, and any tooling generated from the x86 PMU event JSON database. It is the model-specific metrics layer for Tiger Lake and complements the Tiger Lake raw-event JSON files such as virtual memory, cache, memory, frontend, pipeline, uncore, and counter descriptors. Metric groups are the primary user-facing integration point because they let users request broad analysis categories without naming every raw event.

## Risks

The main risk is expression drift: a renamed raw event, changed metric name, or missing PMU alias can break resolution at runtime. Thresholds compound that risk because many are nested expressions over lower-level TMA metrics. Metrics with scheduling constraints may be misleading if a workload cannot collect the required events together without multiplexing. Hardware-specific assumptions such as C-state PMU names, uncore die counts, TSX availability, and MSR access also mean these formulas must remain tied to the Tiger Lake model.

## Test/Build Signals

Useful validation signals are JSON parsing success, perf PMU table generation success, `perf list` showing the Tiger Lake metric names and groups, and `perf stat -M` resolving representative metrics such as `tma_backend_bound`, `tma_memory_bound`, `UNCORE_FREQ`, and `C10_Pkg_Residency` on matching hardware. Runtime smoke tests should watch for unresolved event names, expression parser errors, excessive multiplexing, and nonsensical scaled percentages.
