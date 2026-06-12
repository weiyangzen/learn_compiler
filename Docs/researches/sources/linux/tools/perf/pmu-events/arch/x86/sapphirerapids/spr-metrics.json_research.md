# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/spr-metrics.json

## Purpose

This file is a Sapphire Rapids perf PMU metric table. It provides declarative metric definitions for `tools/perf`, letting perf expose higher-level measurements such as C-state residency, CPI, memory and I/O bandwidth, LLC miss latency, Top-down Microarchitecture Analysis (TMA) hierarchy metrics, transactional memory ratios, and UPI bandwidth without hard-coding each formula in C.

The file contains 323 JSON objects. Each object names one metric and gives perf's metric expression evaluator the formula, presentation units, grouping metadata, user-facing descriptions, and optional bottleneck thresholds. The dominant content is the TMA hierarchy: 255 metric names begin with `tma_`, spanning TopdownL1 through TopdownL6 and more specialized bottleneck groups.

## Important APIs and Data Structures

The data structure is a top-level JSON array of metric objects. The common keys observed in this file are:

- `MetricName`: stable metric identifier used by perf users and by other metric expressions.
- `MetricExpr`: perf metric expression language formula. Expressions reference raw PMU events, uncore events, MSR events, tool-provided variables, helper functions, and other metrics.
- `BriefDescription`: short user-facing summary.
- `PublicDescription`: longer explanation for selected metrics.
- `MetricGroup`: semicolon-separated group tags such as `TopdownL1`, `TmaL1`, `MemoryBW`, `Offcore`, `Server`, `Power`, `Summary`, `Flops`, `Branches`, and `MemoryTLB`.
- `ScaleUnit`: display scaling. This file uses values including `100%`, `1MB/s`, `1per_instr`, `1ns`, `1GHz`, `1cycles / transaction`, and `1SMI#`.
- `MetricThreshold`: bottleneck or diagnostic threshold expression. 165 metrics define one.
- `MetricConstraint`: scheduling constraint hints. Six metrics use constraints such as `NO_GROUP_EVENTS`, `NO_GROUP_EVENTS_NMI`, or `NO_THRESHOLD_AND_NMI`.
- `DefaultMetricgroupName` and `MetricgroupNoGroup`: default grouping metadata used by selected Topdown metrics. Twelve metrics define these fields.

`MetricExpr` is the central API contract. It includes arithmetic, `min` and `max`, ternary-like `if ... else` expressions, escaped raw event syntax such as `cpu@UOPS_RETIRED.MS\,cmask\=1@`, uncore syntax such as `uncore_cha_0@event\=0x1@`, MSR events such as `msr@tsc@`, and helper variables such as `#SMT_on`, `#num_packages`, `#num_dies`, `#num_cpus_online`, `#SYSTEM_TSC_FREQ`, and `#has_pmem`. It also uses perf helper functions including `source_count(...)` and `has_event(...)`.

## Control Flow

There is no executable control flow in the JSON itself. Runtime control flow is implied by perf's metric loading and expression evaluation pipeline:

1. Perf selects the Sapphire Rapids event table for the running CPU model.
2. The JSON metric objects are parsed into perf metric definitions.
3. User-selected metric names or metric groups determine which objects are active.
4. Perf resolves each `MetricExpr` into a dependency graph of raw PMU events, tool variables, helper calls, and other metric names.
5. Perf schedules the needed events while honoring any `MetricConstraint` fields.
6. Sampled counts are substituted into expressions, conditional branches are evaluated, and the resulting values are scaled according to `ScaleUnit`.
7. `MetricThreshold` expressions can mark metrics as notable bottlenecks when their computed values cross the encoded thresholds.

The TMA metrics form a layered dependency graph. Level 1 metrics such as `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, and `tma_retiring` derive from topdown slots. Level 2 and deeper metrics break those categories down into fetch bandwidth, fetch latency, memory bound, core bound, branch mispredicts, machine clears, port utilization, TLB behavior, memory latency, memory bandwidth, and individual bottleneck estimates.

## Dependencies

The file depends on perf support for Sapphire Rapids event names and expression syntax rather than on local code symbols. Important event families and variables include:

- Core PMU events: `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `UOPS_*`, `TOPDOWN.SLOTS`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_*`, `DTLB_*`, `ITLB_*`, `ICACHE_DATA.STALLS`, `L1D.*`, `L2_*`, and `ARITH.*`.
- Uncore events: `UNC_M_CAS_COUNT.*`, `UNC_M_PMM_*`, `UNC_CHA_*`, `UNC_IIO_*`, `UNC_P_*`, and UPI-related events.
- MSR and power events: `msr@tsc@`, `msr@aperf@`, `msr@smi@`, `power@energy-pkg@`, and `power@energy-ram@`.
- Topdown pseudo-events: escaped names such as `topdown\-fe\-bound`, `topdown\-be\-bound`, `topdown\-bad\-spec`, `topdown\-retiring`, `topdown\-fetch\-lat`, `topdown\-heavy\-ops`, and `topdown\-br\-mispredict`.
- Perf environment variables: package/die/CPU counts, system TSC frequency, SMT state, PMem availability, and elapsed `duration_time`.
- Metric-to-metric dependencies: many TMA formulas reference prior metrics by `MetricName`, so renaming or removing a metric can break dependent formulas even if the raw events still exist.

## Integration Points

This file integrates with the Linux perf PMU events infrastructure under the architecture-specific path for x86 Sapphire Rapids. It is part of the data consumed by perf's PMU event table generation and runtime metric lookup. Users encounter these definitions through commands such as metric listing, metric group selection, and metric collection on Sapphire Rapids systems.

The semicolon-delimited `MetricGroup` tags are integration points for user workflows and perf UI/reporting. Groups like `Default`, `Summary`, `TopdownL1`, `TopdownL2`, `MemoryBW`, `MemoryLat`, `Offcore`, `Server`, `Power`, `Flops`, `SMT`, and `PGO` let perf present related metrics together and allow users to request families of metrics rather than individual names.

The `MetricThreshold` fields integrate with perf's bottleneck reporting. They encode architecture-specific heuristics, often chaining parent thresholds so that child metrics are highlighted only when the broader category is already significant. The `MetricConstraint` fields integrate with event scheduling, especially for formulas that cannot be safely grouped or thresholded under NMI constraints.

## Risks

The highest risk is expression fragility. `MetricExpr` strings combine raw event names, escaped event encodings, helper variables, metric names, conditional logic, and arithmetic. A typo in an event, escape sequence, metric reference, or helper variable can remain syntactically valid JSON while failing only during perf metric parsing or collection.

Several formulas divide by event counts or by sums of derived metrics. Workloads with zero counts can produce undefined or unstable ratios unless the expression explicitly guards them. Some expressions do use `if ... else`, `min`, `max`, or `has_event(...)`, but many ratio formulas rely on perf's runtime handling of zero denominators.

The TMA dependency graph is dense. A base metric change can shift many derived bottleneck estimates, and a rename can break downstream expressions. This is especially important for `tma_info_*` and parent Topdown metrics used by multiple lower-level formulas.

Hardware availability is another risk. Formulas that depend on PMem/CXL-style counters, uncore CHA/IIO/UPI events, power events, MSRs, or TSX events may produce zeros, be hidden, or fail depending on CPU configuration, kernel PMU support, permissions, and whether `#has_pmem`, `#SMT_on`, or `has_event(...)` gates are correct.

The threshold values are encoded policy. They may be valid for Sapphire Rapids tuning guidance but are not mechanically validated by JSON parsing. Incorrect thresholds would not break builds, but they would mislead bottleneck diagnosis.

## Test and Build Signals

The file is valid JSON: `jq` parsed it successfully and counted 323 metric objects. Field-shape inspection found only the expected metric-table keys listed above. Additional aggregate checks found 165 metrics with `MetricThreshold`, 130 with `PublicDescription`, 6 with `MetricConstraint`, and 12 with default Topdown grouping fields.

Useful validation signals for future changes include:

- JSON syntax validation with `jq`.
- Perf PMU event table generation in the Linux build system.
- Metric parser tests that resolve every `MetricExpr`, every referenced event, and every metric-to-metric dependency.
- Runtime smoke tests on Sapphire Rapids hardware for representative groups: `TopdownL1`, `TopdownL2`, `Summary`, `MemoryBW`, `MemoryLat`, `Power`, `SoC`, `Flops`, and TSX metrics.
- Negative/edge tests for systems without PMem, without TSX events, with SMT disabled, and with restricted MSR or power event access.

