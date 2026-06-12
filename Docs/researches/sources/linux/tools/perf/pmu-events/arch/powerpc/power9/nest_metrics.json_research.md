# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/nest_metrics.json

## Purpose

This file defines 10 POWER9 nest and memory-bandwidth metrics. It covers chip-level read and write bandwidth, PowerBUS frequency, CPM cycle counting, MCS read/write bandwidth split by MCS unit, combined MCS memory bandwidth, and a lower-case `powerbus_freq` metric for nest IMC events.

## Important APIs/Data Structures

The file is a top-level JSON array of metric descriptor objects. Observed keys are `MetricExpr`, `MetricName`, `MetricGroup`, `ScaleUnit`, and `AggregationMode`.

`MetricExpr` references non-core PMUs using event syntax such as `hv_24x7@...@`, `nest_mcs01_imc@...@`, `nest_mcs23_imc@...@`, and `nest_powerbus0_imc@...@`. `ScaleUnit` provides unit scaling, such as `1.6e-2MB`, `6.1e-5MiB`, `6.1e-5MB`, `2.5e-7GHz`, and `1e-9GHz`. `AggregationMode` is present on chip and core scoped metrics, including `PerChip` and `PerCore`.

The metric groups are `Memory_BW`, `memory-bandwidth`, and ungrouped records.

## Control Flow

The file has declarative metric flow. A perf metric evaluator parses each expression, resolves the named nest or hypervisor PMU events, sums the relevant channels, applies `ScaleUnit`, and aggregates according to `AggregationMode` when present.

The bandwidth metrics are additive: read and write metrics sum multiple MCS port dispatch events. Frequency metrics use cycle events and scaling rather than summing memory traffic.

## Dependencies

This file depends on perf support for PMU-qualified event references in metric expressions, including escaped commas and parameter placeholders such as `chip\\=?` and `core\\=?`. It also depends on availability of `hv_24x7`, `nest_mcs01_imc`, `nest_mcs23_imc`, and `nest_powerbus0_imc` PMUs on the target system.

The file depends on metric tooling honoring `ScaleUnit` and `AggregationMode`; otherwise values may be reported with incorrect units or aggregation semantics.

## Integration Points

The file integrates POWER9 nest and uncore counters into perf metrics. It provides user-facing memory bandwidth metrics that complement core PMU memory and cache events from other POWER9 JSON files.

The `hv_24x7` metrics integrate with chip-scoped and core-scoped aggregation, while the `nest_*_imc` metrics integrate with IMC-specific memory bandwidth counters.

## Risks

The expressions contain escaped punctuation and PMU parameter placeholders. Incorrect escaping or parser changes could break metric resolution even when the JSON syntax is valid.

The file mixes decimal MB and binary MiB scale units. Users comparing `Memory-bandwidth-MCS` with `mcs01-read` or `mcs23-write` should account for the different unit labels.

Availability of nest or hypervisor PMUs is platform dependent, so metrics can parse successfully but fail or be unavailable at runtime.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 10 metric records. The discovered schema keys are `AggregationMode`, `MetricExpr`, `MetricGroup`, `MetricName`, and `ScaleUnit`.

Observed group counts are 2 `Memory_BW` metrics, 5 `memory-bandwidth` metrics, and 3 ungrouped metrics. Validation should include expression parsing, PMU-qualified event resolution, scale-unit handling, and aggregation-mode handling.
