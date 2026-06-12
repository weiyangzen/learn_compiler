# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/gnr-metrics.json

## Purpose

This JSON file defines Granite Rapids derived metrics for Linux `perf`. Unlike raw PMU event files, each entry describes a metric expression that combines hardware events, uncore events, MSR-derived counters, constants, topology variables, and helper formulas into user-facing measurements.

The file is the main Granite Rapids metric catalog. It covers power residency, CPU frequency and utilization, memory bandwidth and latency, NUMA locality, instruction mix, front-end and back-end Top-Down Microarchitecture Analysis, branch behavior, TLB misses, floating-point and vector utilization, system-level bandwidth, SMI activity, and issue/bottleneck helper metrics.

## Important APIs/Data Structures

The top-level structure is an array of 325 metric objects. Important fields are:

- `MetricName`: the perf-visible metric identifier, such as `cpi`, `memory_bandwidth_total`, `tma_frontend_bound`, `tma_memory_bound`, and `tma_info_system_socket_clks`.
- `MetricExpr`: the expression evaluated by perf's metric engine. Expressions reference PMU event aliases, uncore aliases, MSR aliases, variables such as `#num_packages`, `#num_dies`, and `#SYSTEM_TSC_FREQ`, and intermediate metrics defined in this same catalog.
- `MetricGroup`: semicolon-delimited groups used for discovery and bulk selection. Many entries map into Top-Down levels, bottleneck groups, memory groups, power groups, and issue groups.
- `BriefDescription` and `PublicDescription`: user documentation for the metric.
- `ScaleUnit`: optional display scaling, for example percentages, per-instruction units, GHz, or bandwidth units.
- `MetricThreshold`: optional threshold expressions used to flag suspicious or important metric values.
- `MetricConstraint`, `DefaultMetricgroupName`, and `MetricgroupNoGroup`: optional scheduling and grouping hints for perf's metric collection.

The data includes both top-level metrics and helper metrics. Examples include direct user metrics such as `cpu_utilization`, `loads_per_instr`, and `upi_data_transmit_bw`, plus many `tma_info_*` helpers that feed higher-level Top-Down or system metrics.

## Control Flow

There is no imperative control flow in this file. The effective flow is driven by perf's metric parser and evaluator:

1. Load metric objects from the Granite Rapids metric JSON.
2. Register each `MetricName`, expression, group membership, scaling rule, and description.
3. Resolve raw events and dependent metric names used inside `MetricExpr`.
4. Schedule all required counters subject to metric constraints and event availability.
5. Evaluate expressions after collection and render scaled metric values.
6. Apply threshold expressions when available.

Metric dependency ordering matters even though the JSON itself is a flat array. For example, high-level `tma_*` metrics can depend on `tma_info_*` helper formulas, and system metrics can depend on topology variables and uncore counter aliases.

## Dependencies

This file depends on raw core PMU event aliases from Granite Rapids event files, including front-end and memory events from this same directory. It also depends on uncore PMU aliases, cstate and MSR aliases such as `msr@tsc@`, perf metric expression syntax, and perf's built-in topology variables.

The metric groups referenced in `MetricGroup` correspond to names documented in `metricgroups.json`. The relationship is name-based: `gnr-metrics.json` assigns metrics to groups, while `metricgroups.json` gives those groups descriptions.

The file also depends on Granite Rapids-specific hardware topology and counter semantics. Expressions involving sockets, dies, PCU counters, UPI, IIO, CXL, local and remote DRAM, and offcore response events assume the platform exposes the relevant PMUs and aliases.

## Integration Points

The main integration point is perf's metric subsystem. Users can request individual metrics by `MetricName` or select collections by `MetricGroup`. Groups such as `Default`, `Summary`, `Power`, `SoC`, `Mem`, `MemoryBW`, `MemoryLat`, `TopdownL1` through `TopdownL6`, and `tma_*_group` connect these metrics to `perf stat -M` workflows.

This file integrates raw event files into higher-level analysis. Front-end aliases feed metrics such as DSB coverage, MITE usage, instruction-cache misses, branch resteers, and front-end latency. Memory aliases feed load latency, memory bandwidth, local/remote DRAM, offcore, NUMA, and TLB metrics.

It also functions as a dependency graph among metrics. Many `tma_info_*` entries are internal building blocks for visible Top-Down categories, bottleneck estimates, and threshold calculations.

## Risks

Expression correctness is the primary risk. A typo in an event alias, helper metric name, topology variable, or operator can break evaluation or produce misleading results. Because many metrics are chained, one helper error can affect multiple top-level metrics.

Scheduling and multiplexing risk is significant. Some metrics combine core, uncore, MSR, cstate, and topology-derived inputs, and those may not be collectable together on every system. The file includes constraint-related fields for some entries, but unsupported PMUs or unavailable counters can still affect output.

Units and scaling need careful maintenance. `ScaleUnit` values must match the expression numerator and denominator; otherwise perf can display plausible but wrong percentages, bandwidths, frequencies, or per-instruction rates.

Platform specificity is another risk. Granite Rapids server systems may vary in package, die, uncore, UPI, CXL, and memory configuration. Expressions using `#num_packages`, `#num_dies`, or uncore event aliases need to remain robust across supported layouts.

## Test/Build Signals

`jq` parses the file as an array with 325 entries. Good build signals include successful perf PMU event generation and metric validation without unresolved metric names or events.

Runtime validation should include `perf list` showing representative metrics and groups, plus `perf stat -M` runs for default, Top-Down, memory, power, and SoC metric sets on Granite Rapids hardware. Important checks are that dependent expressions resolve, unsupported uncore metrics fail gracefully when hardware is absent, percentage metrics are scaled consistently, and threshold-bearing metrics do not produce parser errors.
