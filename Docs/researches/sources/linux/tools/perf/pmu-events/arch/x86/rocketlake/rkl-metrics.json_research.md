# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/rkl-metrics.json

## Purpose

`rkl-metrics.json` defines Rocket Lake derived perf metrics. It contains 243 metric records spanning power residency, SMI accounting, uncore frequency, Topdown Microarchitecture Analysis levels, bottleneck estimates, instruction mix, memory hierarchy behavior, TLB behavior, frontend behavior, floating-point utilization, system utilization, and TSX metrics.

Unlike the event JSON files, this file primarily defines formulas in `MetricExpr` rather than raw PMU event encodings.

## Important APIs and Data Structures

The file is a JSON array of metric dictionaries. Core fields are:

- `MetricName`: alias used by perf metrics, such as `tma_backend_bound`, `tma_branch_mispredicts`, `tma_dtlb_load`, `tma_info_thread_ipc`, `UNCORE_FREQ`, and `smi_cycles`.
- `MetricExpr`: expression language formula combining events, other metrics, constants, runtime variables, and helper functions such as `max`.
- `MetricGroup`: semicolon-separated grouping labels used by perf to organize metrics.
- `BriefDescription` and optional `PublicDescription`: user-facing explanations.
- `MetricThreshold`: optional guidance expression for when a metric is notable. There are 151 threshold-bearing records.
- `ScaleUnit`: optional display scaling or unit. There are 118 records with this field.
- `MetricConstraint`: present on 24 records, commonly to mark formulas that should avoid grouped scheduling with conflicting event requirements.

The metric set includes base categories such as `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, and `tma_retiring`, plus many nested `tma_info_*` and bottleneck metrics.

## Control Flow

The file is declarative. Runtime behavior follows perf's metric evaluation pipeline:

1. Perf loads generated metric metadata for Rocket Lake.
2. A user selects a metric or metric group.
3. Perf parses `MetricExpr` and resolves referenced events, runtime variables, and other metrics.
4. It schedules and collects the required PMU events.
5. It evaluates expressions, applies scale units, and can expose threshold status or grouped metric views.

Metric dependencies form a graph. Some formulas consume direct event aliases from files such as `pipeline.json`, `virtual-memory.json`, cache/memory/frontend/floating-point files, MSR events, cstate events, and uncore counters. Other formulas consume intermediate `tma_*` metrics defined elsewhere in this same file.

## Dependencies

The file depends on the Rocket Lake event catalogs for event names referenced in expressions. Pipeline dependencies include branch, assist, topdown, cycle, instruction, and uop aliases. Virtual-memory dependencies include DTLB and ITLB miss aliases. Other dependencies include power/cstate PMUs, MSR events such as `msr@tsc@`, `msr@aperf@`, and `msr@smi@`, runtime variables such as `duration_time` and `#num_dies`, and uncore clock inputs used by `UNCORE_FREQ`.

The metric expression language must support escaped event names, conditional expressions, arithmetic, grouped metrics, and constraints such as `NO_GROUP_EVENTS`.

## Integration Points

The file is the integration layer that turns raw Rocket Lake PMU aliases into user-facing performance diagnoses. It integrates with `perf stat -M`, metric groups such as `TopdownL1`, `TopdownL2`, `Power`, `SoC`, `MemoryTLB`, `Frontend`, `Branches`, `Flops`, and `Summary`, and with threshold-guided analysis workflows.

It also integrates across several Rocket Lake JSON files. For example, branch metrics consume `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*`, memory/TLB metrics consume DTLB and ITLB events, power metrics consume cstate and MSR counters, and system metrics consume uncore or duration-derived quantities.

## Risks

Metric expressions are sensitive to exact event and metric names. Renaming an event in an event file or a metric in this file can break dependent formulas.

Division-heavy formulas can be fragile when denominators are zero or when prerequisite events are multiplexed. The file uses guards such as `max(...)` and conditional expressions in some places, but not every ratio has an explicit guard.

Metric grouping and constraints matter for correctness. Removing `MetricConstraint` from formulas that should not schedule grouped events can produce invalid or misleading results. Conversely, over-constraining metrics can reduce usability.

Because many metrics depend on intermediate `tma_*` values, an error in a base metric can propagate into many higher-level bottleneck and information metrics.

## Test and Build Signals

Useful validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/rkl-metrics.json` succeeds.
- The file contains 243 metric records.
- There are 24 records with `MetricConstraint`, 151 with `MetricThreshold`, 118 with `ScaleUnit`, and 111 with `PublicDescription`.
- Representative metrics should be discoverable through perf metric listings: `tma_backend_bound`, `tma_frontend_bound`, `tma_branch_mispredicts`, `tma_dtlb_load`, `tma_info_thread_ipc`, `UNCORE_FREQ`, and `smi_cycles`.
- Metric parser tests should resolve intra-file dependencies among `tma_*` formulas and event dependencies from the Rocket Lake event catalogs.
