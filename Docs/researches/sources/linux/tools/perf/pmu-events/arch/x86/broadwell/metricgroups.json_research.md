# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/metricgroups.json

## Purpose

`metricgroups.json` is the Broadwell metric-group description table for Linux `perf`. It maps metric group names to human-readable descriptions so `perf list`, generated metric documentation, and metric selection UIs can explain what a group means.

The file contains 124 group descriptions. Most legacy group names share the description `Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet`, while top-down and `tma_*` groups provide more specific descriptions for hierarchy levels, category contributors, and issue tags.

## Important APIs and Data Structures

The file is a single JSON object, not an array. Each key is a metric group identifier and each value is a display description string.

Important key families include:

- high-level domains such as `Backend`, `Frontend`, `BadSpec`, `Retire`, `Pipeline`, `Mem`, `Power`, `SoC`, `Branches`, `Flops`, `Server`, and `Summary`;
- memory and cache groups such as `MemoryBW`, `MemoryLat`, `MemoryTLB`, `CacheHits`, `CacheMisses`, `MemOffcore`, and `Snoop`;
- top-down levels `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group`;
- TMA contributor groups such as `tma_backend_bound_group`, `tma_frontend_bound_group`, `tma_bad_speculation_group`, `tma_retiring_group`, `tma_memory_bound_group`, and `tma_core_bound_group`;
- issue groups such as `tma_issueBW`, `tma_issueLat`, `tma_issueTLB`, `tma_issueRFO`, and related names.

## Control Flow

There is no executable control flow. Perf consumes this object as lookup metadata:

1. Metric definitions elsewhere assign metrics to one or more group names.
2. The pmu-events tooling reads this file and associates known group names with descriptions.
3. Perf list and metric display paths use the descriptions when presenting groups to users.
4. Unknown or misspelled group names in metric definitions may still exist as strings, but they lose the intended documentation contract.

## Dependencies

This file depends on the group names used by Broadwell metric definitions in the same PMU event directory. It also depends on perf's expectation that metric group descriptions are stored as a JSON object of string-to-string mappings.

The descriptions reference Intel's Top-down Microarchitecture Analysis taxonomy, so the naming is semantically coupled to Broadwell TMA metric definitions and to user expectations around `TopdownL*` and `tma_*_group` names.

## Integration Points

The direct integration point is the perf metric metadata pipeline. Group names in this file are useful only when they match `MetricGroup` values in Broadwell metric JSON files.

The file also integrates with command-line workflows. Users selecting groups such as `TopdownL1`, `MemoryBW`, or `tma_memory_bound_group` depend on stable group names, and users browsing available metrics depend on the descriptions to understand each grouping.

## Risks

The main risk is name drift. If a metric references a group that is renamed or removed here, documentation and discovery degrade even if the metric expression still parses.

Because many descriptions are intentionally generic, the file provides limited validation of whether a metric belongs in a given group. A wrongly assigned metric may look plausible in perf output. The parallel legacy names, underscore variants, and `tma_*` names also create typo risk.

This file has no event encodings, so hardware-counting risk is low. Its risk is mostly user-facing discoverability and taxonomy correctness.

## Test and Build Signals

Useful validation signals include:

- `jq 'keys | length' sources/linux/tools/perf/pmu-events/arch/x86/broadwell/metricgroups.json` reports 124 group names.
- The file parses as a JSON object rather than an array.
- Perf's pmu-events generation should complete without metric-group metadata parse errors.
- Cross-checks should confirm that metric `MetricGroup` tokens used in Broadwell metric definitions have matching descriptions where intended.
- Runtime smoke testing would use `perf list` or metric-list commands on Broadwell-capable builds to confirm group descriptions appear for representative groups such as `TopdownL1`, `MemoryBW`, and `tma_backend_bound_group`.
