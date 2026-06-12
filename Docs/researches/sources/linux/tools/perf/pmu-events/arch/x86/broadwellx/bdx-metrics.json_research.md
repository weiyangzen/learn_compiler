# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/bdx-metrics.json

## Purpose

This JSON file defines BroadwellX derived perf metrics rather than raw hardware event encodings. It is an array of 186 metric objects consumed by the Linux perf PMU events pipeline for the `arch/x86/broadwellx` model. The metrics turn raw event counts, model variables, uncore events, MSR pseudo-events, and other named metrics into higher-level measurements such as package C-state residency, IPC, frequency, top-down microarchitecture analysis categories, memory bandwidth, cache behavior, floating-point intensity, and branch/front-end/backend bottleneck indicators.

## Important APIs/data structures

The data structure is a JSON array whose records use perf pmu-events metric fields:

- `MetricName`: stable metric identifier referenced by users, metric groups, thresholds, and other metric expressions.
- `MetricExpr`: perf metric expression evaluated from event counts and runtime variables. Expressions include arithmetic, `max(...)`, conditional `if ... else ...`, named raw events, uncore syntax such as `cbox@...@`, MSR syntax such as `msr@tsc@`, and variables such as `#SMT_on`, `#num_cores`, `#num_packages`, `#num_dies`, and `duration_time`.
- `MetricGroup`: semicolon-separated group labels. The file uses many top-down and domain groups, including `TopdownL1` through `TopdownL6`, `tma_*_group`, `Backend`, `Frontend`, `Mem`, `MemoryBW`, `Flops`, `Branches`, and `Summary`.
- `ScaleUnit`: optional scaling and display unit, used for percentages, rates, bandwidth, cycles, instructions, or ratios.
- `MetricThreshold`: optional threshold expression for perf metric coloring or highlighting. Present on 95 records.
- `MetricConstraint`: optional scheduling/evaluation constraint. Present on 20 records, usually where metric formulas require specific event co-scheduling semantics.
- `MetricgroupNoGroup`: optional marker on 12 records controlling group behavior in generated metric groups.
- `BriefDescription` and `PublicDescription`: human-facing descriptions shown by perf list/reporting tools.

## Control flow

There is no executable control flow in the file. Runtime flow is data-driven:

1. perf's pmu-events tooling parses the JSON array for the BroadwellX model.
2. Each object becomes a metric table entry keyed by `MetricName`.
3. When a metric or group is requested, perf resolves every event and metric name referenced by `MetricExpr`.
4. perf schedules the underlying PMU events, including core events, uncore PMUs (`cbox`, memory controller, QPI), MSR events, and pseudo variables.
5. After measurement, perf evaluates `MetricExpr`, applies `ScaleUnit`, and can apply `MetricThreshold` or grouping metadata for presentation.

The file contains layered metric dependencies. Basic information metrics such as residency, IPC, frequency, bandwidth, and event-per-instruction ratios feed higher-level top-down metrics such as `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, and descendants under memory, core, retire, branch, and fetch categories.

## Dependencies

The metric expressions depend on raw events defined in peer BroadwellX event JSON files and on perf's expression parser. Examples visible in the file include core event names such as `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, `DTLB_LOAD_MISSES.WALK_COMPLETED`, `L1D.REPLACEMENT`, `MEM_LOAD_UOPS_RETIRED.L1_HIT`, `FP_ARITH_INST_RETIRED.SCALAR`, `BR_MISP_RETIRED.ALL_BRANCHES`, and `IDQ_UOPS_NOT_DELIVERED.CORE`.

The file also depends on uncore event syntax and filters, for example `cbox@UNC_C_TOR_INSERTS.OPCODE,...@`, memory-controller events such as `UNC_M_CAS_COUNT.RD`, QPI events such as `UNC_Q_TxL_FLITS_G0.DATA`, and MSR pseudo-events such as `msr@tsc@`, `msr@aperf@`, and `msr@smi@`. Runtime variables such as `duration_time`, `#SMT_on`, `#core_wide`, `#num_cores`, `#num_packages`, `#num_dies`, and `#SYSTEM_TSC_FREQ` are supplied by perf rather than this file.

## Integration points

This file integrates with `metricgroups.json` through shared group names, and with the raw event JSON files in the same BroadwellX directory through event names referenced by `MetricExpr`. It is architecture/model-specific input for generated perf metric tables, and user-visible integration occurs through commands such as `perf list metric`, `perf stat -M <metric>`, and metric group selection.

The file is also an implicit contract for expression parsing. Escaped event syntax, uncore filters, semicolon-separated groups, nested metric references, and conditionals all need to remain acceptable to perf's pmu-events tooling.

## Risks

The main risk is silent metric drift. A typo in `MetricName`, `MetricExpr`, or an event reference can break only selected metrics while leaving JSON syntax valid. Expressions that divide by event counts can produce invalid or noisy values when denominators are zero or when events cannot be scheduled together. Model variables and uncore PMUs may be absent, unavailable to unprivileged users, or topology-dependent, so some metrics can fail or degrade on systems that are not exactly BroadwellX server-class hardware.

Another risk is dependency ordering and recursive references among `tma_*` metrics. Because formulas reference other metrics, generator and runtime validation must catch unknown names, cycles, unsupported operators, and incompatible `MetricConstraint` requirements.

## Test/build signals

Useful validation signals are JSON parsing with `jq`, pmu-events generation in the Linux tools build, and perf runtime listing of BroadwellX metrics. A focused static check should confirm all 186 records have `MetricName` and `MetricExpr`, all referenced raw events exist in the model or shared perf event tables, group names resolve to descriptions where expected, and all expressions parse under perf's metric grammar. Runtime smoke tests would use `perf list` and a small `perf stat -M` selection on BroadwellX-capable hardware or a build test that regenerates perf's pmu-events tables without warnings.
