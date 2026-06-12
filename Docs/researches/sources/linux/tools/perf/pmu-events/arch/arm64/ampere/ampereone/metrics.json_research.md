# Research: sources/linux/tools/perf/pmu-events/arch/arm64/ampere/ampereone/metrics.json

## Purpose
This JSON file defines 56 derived perf metrics for AmpereOne, focused on derived perf metrics expressed from events in the same PMU catalog. It maps `MetricName` entries to `MetricExpr` formulas and grouping metadata so perf can present higher-level ratios or rates instead of only raw counters.

## Important APIs/Data Structures
Important data fields are `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, and `ScaleUnit`; this file uses keys: `ArchStdEvent, BriefDescription, DefaultMetricgroupName, MetricExpr, MetricGroup, MetricName, ScaleUnit`. Representative metrics are `branch_miss_pred_rate, bus_utilization, l1d_cache_miss_ratio, l1i_cache_miss_ratio, Miss_Ratio;l1d_cache_read_miss, l2_cache_miss_ratio, l1i_cache_read_miss_rate, l2d_cache_read_miss_rate`.

## Control Flow
There is no imperative control flow in the file. During PMU table generation, the JSON loader reads each metric object, resolves event names referenced in `MetricExpr`, and emits metric metadata into perf's generated event tables.

## Dependencies
This file depends on the perf PMU JSON schema, shared Arm architecture standard event definitions.

## Integration Points
Integration is by path placement under the arm64 PMU events tree: the directory identifies the vendor/model or system PMU, while this filename contributes the topical event group shown by perf. Generated tables use these records for event lookup, descriptions, grouping, and metric display. The visible metric groups include `Bus, Cache, Default;TopdownL1, General, InstructionMix, Miss_Ratio;DTLB_Effectiveness, Miss_Ratio;ITLB_Effectiveness, Miss_Ratio;L1D_Cache_Effectiveness`.

## Risks
Metric expressions can silently become unusable when a referenced event is renamed or omitted from the matching event catalog. Division-based ratios also depend on denominator events being present and nonzero at runtime.

## Test/Build Signals
Useful signals are successful JSON parsing, pmu-events table generation, and `perf list` showing the representative names on a matching PMU. Metric files additionally need expression validation against the same catalog; event files need generated aliases and raw encodings to appear without duplicate-name or unknown-field warnings.
