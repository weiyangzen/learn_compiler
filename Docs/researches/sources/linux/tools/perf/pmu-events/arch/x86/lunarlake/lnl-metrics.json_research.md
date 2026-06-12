# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/lnl-metrics.json

## Purpose

This file defines Lunar Lake metric formulas for Linux `perf`. It is a JSON array of metric descriptors that compose raw PMU events, MSR counters, cstate counters, constants, and other metrics into user-facing measurements. It covers power residency, SMI reporting, topdown microarchitecture analysis, frontend bottlenecks, memory bottlenecks, branch behavior, floating-point mix, instruction mix, and higher-level bottleneck summary metrics.

The file contains 331 metric objects. Of these, 87 specify `Unit: cpu_atom` and 236 specify `Unit: cpu_core`; the remaining power/MSR style entries omit `Unit`. Several metric names intentionally appear more than once with different units, so `MetricName` must be interpreted with unit context.

## Important APIs/Data Structures

Each metric object uses perf's metric JSON schema. Common fields are:

- `MetricName`: public metric symbol, such as `tma_frontend_bound`, `tma_dram_bound`, `tma_info_memory_l2mpki`, or `C10_Pkg_Residency`.
- `MetricExpr`: perf metric expression. Expressions reference events as `unit@EVENT@`, refer to other metric names, and use operators/functions such as `min`, `max`, conditionals, arithmetic, and escaped event modifiers.
- `MetricGroup`: semicolon-separated grouping tags used by `perf list`, topdown grouping, and UI filtering.
- `ScaleUnit`: result scaling, often `100%` for fractional topdown metrics or custom count units such as `1SMI#`.
- `MetricThreshold`: optional expression used to flag potentially significant bottlenecks.
- `PublicDescription` and `BriefDescription`: explanatory text.
- `DefaultMetricgroupName`, `MetricgroupNoGroup`, and `MetricConstraint`: optional metadata affecting default display, grouping, or scheduling constraints.
- `Unit`: optional PMU unit qualifier, mostly `cpu_atom` or `cpu_core`.

The metric set is structurally split into several domains:

- Power and system-control metrics: package/core C-state residency, SMI cycle percentage, SMI count, uncore frequency, CPU utilization, turbo utilization, and multiplexing checks.
- Atom topdown metrics: L1/L2/L3 categories such as retiring, backend bound, bad speculation, frontend bound, branch detect/resteer, decode, predecode, icache/itlb misses, machine clears, resource bound, and scheduler/resource subcategories.
- Core topdown metrics: broader L1-L5 hierarchy with frontend, backend, bad speculation, retiring, branch mispredicts, fetch bandwidth/latency, memory bound, L1/L2/L3/DRAM bound, ports utilization, microcode sequencer, assists, FP/vector categories, and synchronization/data-sharing categories.
- Informational metrics: instruction mix, branch mix, frontend DSB and icache indicators, memory hit/miss rates, bandwidth, latency, TLB behavior, load/store mix, and bottleneck summary percentages.

## Control Flow

This file is declarative, but the metric evaluator follows an implicit dependency graph:

1. A requested metric is selected by `MetricName`, `MetricGroup`, and PMU `Unit`.
2. `MetricExpr` is parsed by perf's expression evaluator.
3. Raw event references such as `cpu_core@IDQ.DSB_UOPS@` or `cpu_atom@LD_HEAD.ANY_AT_RET@` are resolved to event definitions from architecture event JSON files.
4. References to other metric names, such as `tma_frontend_bound` or `tma_info_thread_clks`, are recursively resolved.
5. The evaluator schedules required hardware events subject to counter constraints and optional `MetricConstraint` rules.
6. Results are scaled according to `ScaleUnit`, grouped through `MetricGroup`, and optionally compared against `MetricThreshold`.

The file encodes a dependency hierarchy. L1 topdown metrics such as `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, and `tma_retiring` feed L2/L3/L4/L5 breakdowns. Informational metrics often feed bottleneck summaries and thresholds.

## Dependencies

Within the listed subset, this file depends directly on event names defined in `frontend.json` and `memory.json`.

Frontend dependencies include:

- `cpu_atom@BACLEARS.ANY@` for atom branch-mispredict-to-unknown-branch analysis.
- `cpu_core@FRONTEND_RETIRED.*@` for code L2 misses, DSB misses, ITLB/STLB misses, MS flows, unknown branches, and retired frontend latency accounting.
- `cpu_core@IDQ.*@`, `cpu_core@IDQ_BUBBLES.*@`, `cpu_core@DSB2MITE_SWITCHES.PENALTY_CYCLES@`, `cpu_core@ICACHE_DATA.STALLS@`, and `cpu_core@ICACHE_TAG.STALLS@` for fetch bandwidth, fetch latency, DSB/MITE, microcode, icache, and itlb metrics.

Memory dependencies include:

- `cpu_atom@LD_HEAD.*@` for memory execution bound, L1 bound, pagewalk, DTLB miss, store-forwarding, and other load-head stall percentages.
- `cpu_atom@MACHINE_CLEARS.MEMORY_ORDERING@` for machine-clear-per-kilo-instruction reporting.
- `cpu_core@OCR.*@`, `cpu_core@OFFCORE_REQUESTS.*@`, and `cpu_core@OFFCORE_REQUESTS_OUTSTANDING.*@` for memory bandwidth, memory latency, false sharing, streaming stores, and L3 miss/l2 MLP analysis.

The file also references many events and metrics outside the three-file subset, such as instruction-retired, branch-retired, topdown synthetic events, floating-point events, cstate counters, and MSR counters. Those references are normal for a metrics file, but they are not defined by the three source files in this work item.

## Integration Points

The main integration point is perf's metric subsystem. Users see these metrics through commands such as metric listing, grouped topdown analysis, or explicit metric selection. Group tags such as `Default`, `TopdownL1`, `TopdownL2`, `TopdownL3`, `Mem`, `Offcore`, `Flops`, `Power`, `Frontend`, `FetchBW`, `FetchLat`, `MemoryBW`, and `MemoryTLB` determine how metrics are discoverable and reported.

The file integrates hybrid CPU support by defining separate atom and core expressions for common names. For example, `tma_backend_bound`, `tma_bad_speculation`, `tma_frontend_bound`, `tma_retiring`, `tma_branch_mispredicts`, `tma_core_bound`, `tma_icache_misses`, `tma_itlb_misses`, and `tma_machine_clears` have unit-specific variants.

It also integrates with event modifiers in perf expressions. Examples include escaped modifiers such as `cpu_core@IDQ.DSB_UOPS\\,cmask\\=0x8\\,inv\\=0x1@` and rate forms such as `cpu_core@FRONTEND_RETIRED.L1I_MISS@R`. These rely on perf expression syntax and raw event definitions in other PMU event files.

## Risks

Duplicate metric names across `cpu_atom` and `cpu_core` are intentional but risky. A consumer that indexes metrics only by `MetricName` can overwrite one unit's expression with another. Unit-aware selection is required.

Metric expressions form a graph, not a flat list. Missing or renamed base events can break many derived metrics. In the visible subset, several expressions depend on `frontend.json` and `memory.json`, while many others require event files outside this work item.

Escaping is correctness-critical. Event names with modifiers use escaped commas and equals signs inside JSON strings; altering escaping can make an expression parse differently or fail in perf.

Thresholds are advisory expressions, not hard correctness conditions. They often combine derived metrics, for example a child category threshold gated by a parent bottleneck. If parent metrics are unavailable or multiplexed, thresholds can produce misleading bottleneck flags.

Some formulas divide by event counts such as instruction counts, cycles, DSB misses, or load-head stalls. Workloads with zero or very small denominators may produce undefined, extreme, or noisy values unless perf's evaluator handles them gracefully.

## Test/Build Signals

The file parses as valid JSON and contains 331 metric objects. A schema scan found the keys `BriefDescription`, `DefaultMetricgroupName`, `MetricConstraint`, `MetricExpr`, `MetricGroup`, `MetricName`, `MetricThreshold`, `MetricgroupNoGroup`, `PublicDescription`, `ScaleUnit`, and `Unit`.

Unit distribution is 87 `cpu_atom` metrics, 236 `cpu_core` metrics, and 8 entries without `Unit`. The most common group tags include `TopdownL3` and `tma_L3_group` with 50 occurrences each, `TopdownL4` and `tma_L4_group` with 46 each, `Mem` with 29, `MemoryTLB` and `Fed` with 25 each, `Offcore` with 23, and `Flops` with 22.

The duplicate `MetricName` scan found expected unit-specific overlaps including `tma_backend_bound`, `tma_bad_speculation`, `tma_branch_mispredicts`, `tma_cisc`, `tma_core_bound`, `tma_frontend_bound`, `tma_icache_misses`, `tma_itlb_misses`, `tma_machine_clears`, and `tma_retiring`.

Useful validation commands for this file are:

```sh
jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/lnl-metrics.json
jq -r '.[].Unit // "none"' sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/lnl-metrics.json | sort | uniq -c
jq -r '.[].MetricName' sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/lnl-metrics.json | sort | uniq -d
```
