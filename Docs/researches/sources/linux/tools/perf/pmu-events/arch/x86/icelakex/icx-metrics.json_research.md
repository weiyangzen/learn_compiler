# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/icx-metrics.json

## Purpose

This file defines derived `perf stat -M` metrics for the Ice Lake Xeon PMU event table. It is a JSON array of 302 metric records that turn raw core, uncore, MSR, cstate, and tool-provided variables into named ratios, percentages, latencies, bandwidths, top-down analysis categories, and system-level summaries.

The metrics cover power residency, CPI and CPU frequency, TLB misses per instruction, I/O and memory bandwidth, LLC miss latency, NUMA locality, instruction delivery, SMI activity, retired load/store density, and a large set of Top-down Microarchitecture Analysis metrics named with `tma_*`.

## Important APIs and Data Structures

Each array element is a metric object consumed by perf's PMU events tooling. Important fields are:

- `MetricName`: the public metric identifier, such as `cpi`, `memory_bandwidth_total`, `tma_backend_bound`, or `UNCORE_FREQ`.
- `MetricExpr`: the expression evaluated by perf from event aliases, metric references, constants, and runtime variables.
- `MetricGroup`: optional semicolon-separated grouping labels such as `Power`, `Mem`, `MemoryBW`, `TopdownL4`, and `tma_L4_group`.
- `BriefDescription` and `PublicDescription`: short and expanded user-facing descriptions.
- `ScaleUnit`: unit/scaling metadata such as `100%`, `1per_instr`, `1MB/s`, `1GHz`, or `1ns`.
- `MetricThreshold`: optional threshold expressions used to flag notable bottlenecks; present on 155 metrics.
- `MetricConstraint`: optional scheduling or collection constraints; present on 24 metrics.
- `DefaultMetricgroupName` and `MetricgroupNoGroup`: optional metadata that affects how related metrics are presented.

The metric expression language references raw event names like `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, `DTLB_LOAD_MISSES.WALK_COMPLETED`, `UNC_CHA_TOR_INSERTS.*`, and `CORE_POWER.*`. It also uses perf pseudo variables and helpers such as `duration_time`, `#SYSTEM_TSC_FREQ`, `#num_packages`, `#num_dies`, and `source_count(...)`.

## Control Flow

There is no executable control flow in this JSON file. The practical flow is data-driven:

1. Perf's PMU event generation step reads this architecture-specific metric list.
2. Each `MetricName` becomes a selectable metric alias.
3. When a user requests a metric or metric group, perf parses `MetricExpr`, resolves every referenced event or metric, schedules the required counters, and samples/counts them.
4. Perf evaluates the expression, applies `ScaleUnit`, and may use `MetricThreshold` to annotate suspicious values.
5. `MetricGroup` and related grouping fields connect the metric to group names defined in `metricgroups.json`.

The expressions frequently compose lower-level metrics into higher-level top-down percentages, so failures can propagate: a missing raw event or base metric can make downstream `tma_*` metrics unavailable or inaccurate.

## Dependencies

This file depends on the wider Ice Lake Xeon PMU event set for raw aliases referenced in `MetricExpr`. Within the listed subset, important direct dependencies include:

- `memory.json` for memory/offcore aliases such as `CYCLE_ACTIVITY.STALLS_L3_MISS`, OCR events, RTM/TX memory events, and offcore outstanding requests.
- `other.json` for `CORE_POWER.LVL0_TURBO_LICENSE`, `CORE_POWER.LVL1_TURBO_LICENSE`, and `CORE_POWER.LVL2_TURBO_LICENSE`, which are used by turbo-license and AVX-related metrics.
- `metricgroups.json` for human-readable descriptions of metric groups referenced by `MetricGroup`.

It also depends on perf's standard PMU parser, event alias resolver, metric expression evaluator, runtime topology variables, cstate/MSR event providers, and uncore CHA event support.

## Integration Points

The main integration point is the Linux perf PMU events pipeline under `tools/perf/pmu-events`. This file contributes architecture-specific metric metadata that is compiled or packaged into perf's generated PMU tables for Ice Lake Xeon systems.

At runtime, users interact with these entries through commands such as metric listing and metric collection. The `MetricGroup` labels let users request families such as top-down levels, memory bandwidth, power, server, offcore, or TLB analysis rather than spelling every metric individually.

The file also integrates with Intel top-down performance methodology. Groups such as `TopdownL1` through `TopdownL6`, `tma_L*_group`, and category-specific groups like `tma_memory_bound_group` or `tma_fetch_latency_group` provide the hierarchy used to diagnose pipeline bottlenecks.

## Risks

The largest risk is expression drift. `MetricExpr` strings must match event aliases supplied elsewhere; renaming or removing a raw event breaks any metric that references it. This is especially sensitive for uncore names such as `UNC_CHA_TOR_INSERTS.*` and helper functions such as `source_count(...)`.

Some formulas include division by event counts or elapsed time. Workloads that do not generate the denominator event can produce undefined, zero, or misleading results depending on perf's evaluator behavior.

Topology-sensitive metrics depend on `#num_packages`, `#num_dies`, cstate events, MSRs, and uncore counters being available and correctly scoped. Incorrect package/die discovery or unsupported counters can skew power, bandwidth, uncore frequency, and latency metrics.

Metric grouping is stringly typed. A typo in `MetricGroup` can silently move a metric out of an expected group or leave a group description unused.

## Test and Build Signals

Useful validation signals are JSON parsing, perf PMU event table generation, and metric expression validation. A simple syntax check is `jq empty sources/linux/tools/perf/pmu-events/arch/x86/icelakex/icx-metrics.json`.

Build-level signals should include the normal `tools/perf` build path that regenerates or consumes PMU event tables. Runtime smoke tests should list Ice Lake Xeon metrics and collect representative groups, for example CPI, memory bandwidth, power residency, and top-down metrics on matching hardware.

Because this file is data-only, failures usually appear as parser errors, missing metric aliases, unschedulable event groups, or runtime messages about unresolved events or invalid metric expressions rather than compile errors in this file itself.
