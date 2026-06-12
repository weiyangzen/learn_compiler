# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/emr-metrics.json

## Purpose

This file defines Emerald Rapids derived metrics for Linux `perf` PMU event tables. Unlike raw event files, it does not encode individual hardware selector values; it provides named formulas that `perf stat -M` and related metric paths can evaluate from architectural, model-specific, uncore, cstate, and synthetic perf events.

The file contains 307 metric objects covering power residency, CPU frequency/utilization, TLB/cache miss ratios, IO and memory bandwidth, NUMA locality, SMI accounting, and a large Top-Down Microarchitecture Analysis metric hierarchy. The metrics turn low-level counters into ratios, percentages, per-instruction rates, bandwidths, latencies, and topdown slot fractions.

## Important APIs/Data Structures

Each top-level array element is a perf metric descriptor. Important fields are:

- `MetricName`: the stable user-facing metric name, such as `cpi`, `tma_frontend_bound`, `memory_bandwidth_read`, or `tma_info_thread_ipc`.
- `MetricExpr`: the formula consumed by perf's metric expression evaluator. Expressions reference event names, other metrics, constants, runtime variables such as `duration_time`, and topology constants such as `#num_packages`, `#num_dies`, or `#SYSTEM_TSC_FREQ`.
- `BriefDescription` and optional `PublicDescription`: short and longer descriptions displayed by perf tooling.
- `MetricGroup`: semicolon-separated grouping tags used for discovery and selection. The file uses groups including `Power`, `SoC`, `Summary`, `Mem`, `MemoryBW`, `MemoryLat`, `TopdownL1` through deeper topdown groups, `HPC`, `Flops`, `Frontend`, `Backend`, `BadSpec`, and many `tma_*_group` tags.
- `ScaleUnit`: output scaling and units, for example `100%`, `1per_instr`, `1GHz`, or `1MB/s`.
- `MetricThreshold`: optional threshold expressions used by perf to flag suspect or bottleneck values.
- `MetricConstraint`: present on a small number of metrics to constrain grouping/NMI behavior, with values including `NO_GROUP_EVENTS`, `NO_GROUP_EVENTS_NMI`, and `NO_THRESHOLD_AND_NMI`.
- `DefaultMetricgroupName` and `MetricgroupNoGroup`: optional grouping metadata for default display behavior.

## Control Flow

The JSON file itself has no executable control flow. Runtime control flow is data-driven:

1. Perf's PMU event tooling loads the Emerald Rapids metric table for a matching x86 model.
2. A user requests one or more metric names or metric groups.
3. Perf parses each selected `MetricExpr`, recursively expands referenced metrics/events, and schedules the needed counters.
4. Counter values are collected, then formulas are evaluated to produce scaled values.
5. Group tags, thresholds, and constraints affect display, warning behavior, and whether events can be grouped together.

Formula dependencies create an implicit evaluation graph. For example, simple metrics such as `cpi` divide `CPU_CLK_UNHALTED.THREAD` by `INST_RETIRED.ANY`, bandwidth metrics divide byte estimates by `duration_time`, and many `tma_*` metrics compose lower-level helper metrics such as `tma_info_thread_slots` or topdown category formulas.

## Dependencies

The metrics depend on the availability and correctness of named raw events and aliases across the Emerald Rapids perf tables. Referenced inputs include core PMU events (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `MEM_LOAD_RETIRED.*`, `L2_RQSTS.*`, `ITLB_MISSES.*`, `DTLB_*`), uncore events (`UNC_CHA_TOR_INSERTS.*`, `UNC_P_*`), cstate events (`cstate_core@...@`, `cstate_pkg@...@`), MSR events (`msr@tsc@`), and perf-provided synthetic quantities such as `duration_time`.

The file also depends on perf's expression language supporting arithmetic, escaped event names, constants prefixed with `#`, metric references, and threshold evaluation. Topdown metrics depend on perf's slot accounting model and on raw event definitions from the same Emerald Rapids platform family.

## Integration Points

This file integrates into the Linux perf PMU event map for Emerald Rapids. It is consumed by the pmu-events generation and lookup flow that turns JSON descriptions into tables available to perf commands.

Primary user-visible integration points are:

- `perf list` metric discovery, where `MetricName`, descriptions, and groups are shown.
- `perf stat -M <metric>` and `perf stat -M <group>`, where `MetricExpr` is evaluated.
- Topdown analysis workflows using `tma_*` and `tma_info_*` metric names.
- Server, HPC, memory, IO, NUMA, power, and SMI summary workflows that rely on group tags rather than hand-selecting events.

The metric names also integrate with other metric expressions in this same file because many formulas refer to helper metrics rather than only raw events.

## Risks

The main correctness risk is formula drift from hardware behavior or raw event naming. If any referenced event is missing, renamed, or semantically different for Emerald Rapids, metric evaluation can fail or silently produce misleading values.

Several expressions divide by counters such as `INST_RETIRED.ANY`, `duration_time`, uncore tick counts, or request counts. Zero or near-zero denominators can produce undefined, noisy, or inflated values for short measurements and idle workloads.

Uncore and topology formulas rely on topology constants such as package and die counts. Incorrect topology discovery can distort socket, die, bandwidth, and residency metrics.

Topdown metrics are especially sensitive to event multiplexing and grouping constraints. Incomplete groups, NMI restrictions, or multiplexed runs can reduce precision, which is why some metrics carry `MetricConstraint` metadata.

Descriptions and group tags are part of the user interface. Typos or stale public descriptions would not break JSON parsing but could mislead users selecting performance metrics.

## Test/Build Signals

Useful validation signals for this file are:

- JSON syntax validation with `jq` or the perf pmu-events build pipeline.
- Successful pmu-events table generation for the x86 Emerald Rapids directory.
- `perf list` showing the expected metric names and groups on a matching system or generated-table test.
- `perf stat -M cpi`, `perf stat -M tma_frontend_bound`, and representative memory/power metrics resolving all referenced events.
- Expression parser tests catching unresolved event names, malformed escaped event names, invalid constants, and divide-by-zero-sensitive formulas.
