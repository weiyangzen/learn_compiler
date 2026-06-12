# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/mtl-metrics.json

## Purpose

This file is a Meteor Lake perf PMU metrics table. It provides derived metrics consumed by the Linux `perf` pmu-events generator and runtime metric engine, rather than raw event encodings. The table has 340 JSON objects that describe power residency, SMI accounting, Intel Top-down Microarchitecture Analysis (TMA), frontend/backend bottlenecks, branch behavior, floating point and integer mix, memory hierarchy behavior, TLB behavior, SMT/system utilization, bandwidth, and other summary metrics for Meteor Lake.

The file covers both Meteor Lake PMU unit classes: 87 entries are scoped to `cpu_atom`, and 243 entries are scoped to `cpu_core`. The first section contains Atom-oriented C-state, SMI, and topdown slot metrics; the larger later section contains Core metrics including TopdownL1 through deeper TMA breakdowns and many `tma_info_*` helper metrics.

## Important APIs/data structures

The top-level data structure is a JSON array of metric objects. Important fields are:

- `MetricName`: stable perf metric identifier, such as `tma_backend_bound`, `tma_frontend_bound`, `tma_info_thread_ipc`, `C10_Pkg_Residency`, and `UNCORE_FREQ`.
- `MetricExpr`: perf metric expression using event references, other metric names, constants, arithmetic, conditional expressions, and helper symbols. Event references use the pmu-events syntax `pmu@event@`, including escaped event modifiers such as `cpu_core@UOPS_RETIRED.SLOTS\\,cmask\\=1@`.
- `MetricGroup`: semicolon-delimited group membership used by `perf list` and grouped metric selection. Frequent groups include `TopdownL1`, `TopdownL2`, `TopdownL3`, `TopdownL4`, `TopdownL5`, `TopdownL6`, `tma_*_group`, `Default`, `Summary`, `Mem`, `Flops`, `Branches`, `MemoryTLB`, `Power`, and `HPC`.
- `Unit`: PMU unit selector, either `cpu_core` or `cpu_atom`. This is central on Meteor Lake because P-core and E-core event namespaces differ.
- `ScaleUnit`: unit scaling metadata, commonly `100%`, but also metric-specific units such as SMI count.
- `MetricThreshold`: optional threshold expression used by perf to highlight suspicious bottleneck values. There are 192 threshold-bearing entries.
- `DefaultMetricgroupName` and `MetricgroupNoGroup`: optional metadata for topdown default grouping and group-free selection. These appear on 8 entries each, mostly topdown L1/L2 metrics.
- `MetricConstraint`: optional scheduling/collection constraints. The file uses 6 constraints: `NO_GROUP_EVENTS`, `NO_GROUP_EVENTS_NMI`, and `NO_THRESHOLD_AND_NMI`.
- `BriefDescription` and `PublicDescription`: user-facing descriptions. Only a small subset includes `PublicDescription`; most entries rely on `BriefDescription`.

Expressions can reference perf special symbols and functions such as `duration_time`, `#num_dies`, `#SMT_on`, `min(...)`, `max(...)`, and Python-like ternary conditionals. Many metrics are also built from earlier metric names, for example higher-level bottleneck metrics subtract or refine `tma_backend_bound`, `tma_frontend_bound`, `tma_retiring`, `tma_memory_bound`, and related base metrics.

## Control flow

There is no executable control flow in the file, but the metric table establishes an evaluation graph for perf:

1. perf discovers this JSON table for the Meteor Lake x86 model and registers the metric names, groups, unit selectors, and expressions.
2. When a user asks for a metric or group, perf resolves `MetricGroup` and `MetricName` to the matching metric objects.
3. perf parses `MetricExpr`, expands raw PMU events such as `cpu_core@CPU_CLK_UNHALTED.THREAD@`, model-specific topdown events such as `cpu_core@topdown\\-fe\\-bound@`, MSR events such as `msr@tsc@`, and references to other metrics.
4. Dependencies are collected subject to constraints such as `NO_GROUP_EVENTS` and `NO_THRESHOLD_AND_NMI`.
5. Runtime event counts are substituted into the expression graph. The expression evaluator handles arithmetic, `min`/`max`, and conditionals such as SMI cycle accounting and SMT-dependent formulas.
6. `ScaleUnit` and threshold metadata are applied to present percentages, rates, counts, or warning conditions.

The order of objects matters mainly for maintainability and readability; metric dependencies are name-based. The file is organized roughly from Atom power/topdown metrics into Core topdown and detailed info metrics.

## Dependencies

The file depends on the perf pmu-events JSON schema and metric expression language. It also depends on Meteor Lake event definitions existing elsewhere in the same perf PMU event database, because most `MetricExpr` values reference raw events not defined in this file.

Key referenced event families include:

- `cpu_core@...@` events: P-core architectural, topdown, frontend, backend, branch, memory, assists, arithmetic, and uncore-related events.
- `cpu_atom@...@` events: E-core topdown, floating point, branch, scheduler, and memory events.
- `cstate_core@...@` and `cstate_pkg@...@` C-state residency events.
- `msr@tsc@`, `msr@aperf@`, and `msr@smi@` MSR-derived counters.
- perf pseudo-events and helpers including `duration_time`, `#SMT_on`, and `#num_dies`.

The file also has internal metric dependencies. TMA leaf metrics often depend on parent metrics so thresholds can be contextual, such as requiring both a child bottleneck and its parent bottleneck to exceed thresholds. Helper metrics like `tma_info_thread_slots`, `tma_info_thread_clks`, `tma_info_system_core_frequency`, and `tma_info_system_socket_clks` are reused across many formulas.

## Integration points

This JSON is integrated by the Linux `tools/perf/pmu-events` build pipeline. During perf builds, pmu-events tooling validates and compiles JSON event and metric tables into generated C data structures. At runtime, `perf list`, `perf stat -M`, metric groups, and topdown-oriented reports use the generated table.

The main integration surface is name compatibility:

- `MetricName` values are user-facing command-line identifiers.
- `MetricGroup` values make grouped invocations such as topdown levels and summaries work.
- `Unit` maps expressions to the correct Meteor Lake hybrid PMU (`cpu_core` versus `cpu_atom`).
- Event names inside `MetricExpr` must match raw event JSON definitions in this architecture directory or shared PMU event tables.
- Internal metric references must resolve to other metrics in this file or available metric tables.

Because this file mixes P-core and E-core metrics, it is also an integration point for hybrid CPU scheduling and aggregation behavior in perf.

## Risks

The largest risk is expression drift: a raw event name, modifier, PMU unit, or helper metric can be renamed elsewhere and leave a metric expression unresolved. This is especially likely for complex expressions with escaped event modifiers or many nested references.

Hybrid CPU handling is another risk. Metrics must use the correct `cpu_core` or `cpu_atom` unit; a unit mismatch can silently select the wrong PMU, fail scheduling, or produce misleading values on systems with both core types.

Thresholds are heuristic. Many `MetricThreshold` entries assume a parent-child TMA relationship, but threshold values may not generalize across workloads, SMT states, kernel versions, multiplexing, or sampling periods.

Several formulas divide by counters that can be zero for short runs, filtered workloads, unavailable events, or metrics that do not apply to a given core type. Some formulas mitigate this with `if`, `min`, or `max`, but many do not, leaving correctness dependent on the perf expression evaluator and event availability.

Scheduling constraints are important. Metrics marked with `NO_GROUP_EVENTS`, `NO_GROUP_EVENTS_NMI`, or `NO_THRESHOLD_AND_NMI` can behave differently from ordinary grouped metrics; ignoring these constraints can cause event scheduling failures or threshold suppression.

Long JSON files are prone to syntax and escaping mistakes. Event references containing commas, equals signs, and hyphens rely on exact escaping for perf's parser.

## Test/build signals

The file parses as valid JSON with `jq empty`. Useful build and validation signals are:

- `tools/perf/pmu-events` JSON validation during a perf build.
- Generated pmu-events tables containing all 340 metric objects without parse warnings.
- `perf list --details` on Meteor Lake showing expected metric names and groups, especially `TopdownL1`, `TopdownL2`, `Default`, `Power`, `Flops`, `Mem`, and `Summary`.
- `perf stat -M <metric>` resolving representative Atom and Core metrics without unresolved event or expression errors.
- Hybrid-system checks confirming `cpu_core` metrics run on Core PMUs and `cpu_atom` metrics run on Atom PMUs.
- Runtime checks for representative groups, including topdown L1/L2, power residency, SMI metrics, floating point mix, memory/TLB metrics, and system utilization metrics.

No source code was executed from this file; the local research check only validated JSON syntax and inspected counts, fields, units, groups, constraints, and representative expression patterns.
