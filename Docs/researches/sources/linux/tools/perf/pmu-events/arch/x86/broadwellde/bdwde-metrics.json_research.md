# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/bdwde-metrics.json

## Purpose

`bdwde-metrics.json` defines the derived `perf stat -M` metrics for Intel Broadwell-DE. It turns raw architectural, core PMU, uncore, MSR, power, and tool-provided symbols into user-facing formulas for top-down microarchitecture analysis, system utilization, memory bandwidth, floating-point throughput, SMI accounting, package/core C-state residency, and supporting informational ratios.

## Important APIs and Data Structures

- The file is a JSON array of 145 metric objects consumed by the perf PMU events generator.
- Required identity fields are `MetricName`, `MetricExpr`, `BriefDescription`, and usually `MetricGroup`.
- Optional presentation and scheduling fields include `PublicDescription`, `ScaleUnit`, `MetricThreshold`, `MetricConstraint`, and `MetricgroupNoGroup`.
- `MetricExpr` is the key data contract. It references event names from sibling Broadwell-DE event JSON files, uncore events, MSR pseudo-events such as `msr@tsc@`, power pseudo-events such as `power@energy-pkg@`, tool variables such as `duration_time`, and topology variables such as `#SMT_on`, `#num_cores`, `#num_cpus`, and `#num_dies`.
- Major metric families include package/core C-state residency, `UNCORE_FREQ`, `smi_cycles`, level 1 top-down metrics (`tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, `tma_retiring`), deeper TMA metrics, memory hierarchy statistics, pipeline and port utilization, instruction mix, and system summary metrics.

## Control Flow

There is no executable control flow in this file. The operational flow is data driven: perf's event table build step parses the JSON, embeds the metric records into generated tables, and later `perf stat` resolves each requested metric by expanding its `MetricExpr` into event reads and arithmetic. Higher-level metrics feed lower-level formulas; for example `tma_backend_bound` is computed from `tma_frontend_bound`, `tma_bad_speculation`, and `tma_retiring`, while `tma_core_bound` subtracts `tma_memory_bound` from `tma_backend_bound`.

Expressions use perf's metric expression language, including conditionals such as SMT-aware formulas, escaped event names, ratios, constants, and threshold predicates. `MetricConstraint` values such as `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_SMT` influence how perf schedules event groups when a formula cannot safely be measured as a normal grouped event set.

## Dependencies

The formulas depend on the Broadwell-DE core event files in the same directory, including cache, frontend, memory, floating-point, pipeline, and other event definitions. They also depend on Broadwell-DE uncore files for events such as memory controller CAS counts and uncore clocking, plus perf's generic MSR, power, duration, topology, and metric-expression support.

The metric group names depend on `metricgroups.json` for readable group descriptions. Many metric names are recursively referenced by other metric expressions, so renaming one metric can break formulas in this same file even when raw event encodings remain unchanged.

## Integration Points

This file integrates with the perf PMU events generation pipeline under `tools/perf/pmu-events`. Generated tables expose the metrics to `perf list`, `perf stat -M <metric>`, grouped metric views, and threshold-based diagnostics. The TMA groups connect to the standard top-down hierarchy, while the informational `tma_info_*` metrics are reusable building blocks for user-facing ratios and system summaries.

## Risks

Formula errors are high impact because they can produce plausible but wrong performance diagnoses. Risks include stale event names, missing uncore dependencies on systems without the expected PMUs, incorrect SMT conditionals, divide-by-zero behavior in low-activity runs, unit mismatches between cycles, seconds, bytes, and percentages, and event scheduling pressure from formulas that reference many counters. Constraint fields must be preserved where simultaneous grouped measurement is unreliable.

## Test and Build Signals

Useful validation signals are successful JSON parsing, successful perf PMU event table generation, `perf list` showing the Broadwell-DE metrics and groups, and `perf stat -M` resolving representative metrics such as `tma_frontend_bound`, `tma_backend_bound`, `tma_memory_bound`, `UNCORE_FREQ`, and `smi_cycles`. Runtime sanity checks should verify percentage metrics scale as expected, no referenced event is reported as unknown on Broadwell-DE, and constrained metrics either schedule correctly or degrade with an explicit multiplexing/grouping warning.
