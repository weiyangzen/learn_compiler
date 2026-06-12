# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/cmn/sys/metric.json

## Purpose
This JSON file defines 8 derived perf metrics for Arm CMN, focused on Arm CMN derived metrics computed from system PMU events. It maps `MetricName` entries to `MetricExpr` formulas and grouping metadata so perf can present higher-level ratios or rates instead of only raw counters.

## Important APIs/Data Structures
Important data fields are `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, and `ScaleUnit`; this file uses keys: `BriefDescription, Compat, MetricExpr, MetricGroup, MetricName, ScaleUnit, Unit`. Representative metrics are `slc_miss_rate, hnf_message_retry_rate, sf_hit_rate, mc_message_retry_rate, rni_actual_read_bandwidth.all, rni_actual_write_bandwidth.all, rni_retry_rate, sbsx_actual_write_bandwidth.all`.

## Control Flow
There is no imperative control flow in the file. During PMU table generation, the JSON loader reads each metric object, resolves event names referenced in `MetricExpr`, and emits metric metadata into perf's generated event tables.

## Dependencies
This file depends on the perf PMU JSON schema, compatibility matching via `Compat`, PMU unit name(s) `arm_cmn`.

## Integration Points
Integration is by path placement under the arm64 PMU events tree: the directory identifies the vendor/model or system PMU, while this filename contributes the topical event group shown by perf. Generated tables use these records for event lookup, descriptions, grouping, and metric display. The visible metric groups include `cmn`.

## Risks
Metric expressions can silently become unusable when a referenced event is renamed or omitted from the matching event catalog. Division-based ratios also depend on denominator events being present and nonzero at runtime.

## Test/Build Signals
Useful signals are successful JSON parsing, pmu-events table generation, and `perf list` showing the representative names on a matching PMU. Metric files additionally need expression validation against the same catalog; event files need generated aliases and raw encodings to appear without duplicate-name or unknown-field warnings.
