# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/metricgroups.json

## Purpose

`metricgroups.json` defines the SkylakeX metric group namespace used by perf to describe and organize metric formulas. Unlike the event JSON files, it does not define PMU event encodings; it maps group names to user-facing descriptions so metrics can be listed, filtered, and documented by category.

## Important APIs and Data Structures

The file is a single JSON object with 138 string-to-string entries:

- Keys are metric group identifiers such as `Frontend`, `Backend`, `MemoryBound`, `Pipeline`, `TopdownL1`, `tma_frontend_bound_group`, and `tma_issueTLB`.
- Values are short descriptions shown to users and tooling. Most legacy-style groups share the description `Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet`.
- `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group` describe top-down breakdown levels.
- `tma_*_group` keys describe metrics contributing to specific top-down categories such as `tma_memory_bound`, `tma_fetch_latency`, `tma_branch_mispredicts`, `tma_ports_utilization`, and `tma_store_bound`.
- `tma_issue*` keys describe issue-oriented groupings such as `$issueBW`, `$issueLat`, `$issueTLB`, `$issueRFO`, and `$issueSyncxn`.

The object shape is the data structure: no nested arrays or event objects are present.

## Control Flow

The file has no executable control flow. Perf's metric loader reads the object as a lookup table:

1. Metric definitions reference group names.
2. The SkylakeX metric group map provides display descriptions for those groups.
3. `perf list`, metric discovery, and documentation output can group related metrics and show a short explanation for each group.

The grouping taxonomy separates broad spreadsheet-derived categories, top-down hierarchy levels, specific top-down metric contributors, and issue tags.

## Dependencies

The keys must match group names used by SkylakeX metric definitions. The file depends on perf's pmu-events metric schema recognizing a per-architecture metric group description map. It also depends on stable naming conventions: mixed legacy names (`Memory_BW`, `Machine_Clears`, `TopdownL1`) and newer generated top-down names (`tma_memory_bound_group`, `tma_L1_group`) coexist and should not be normalized casually.

## Integration Points

This file integrates with SkylakeX metric formulas rather than with raw PMU event programming. It is the bridge between metric names and the group labels users see when listing metrics. It also ties the event catalogs in `frontend.json`, `memory.json`, `pipeline.json`, and other SkylakeX files into higher-level categories such as front-end bound, memory bound, bad speculation, retiring, and core bound.

Tools that generate perf documentation or metric tables can use these descriptions to explain why multiple metrics appear under the same group.

## Risks

The main risk is drift between metric definitions and group descriptions. If a metric references a group missing from this map, user-facing output may lose descriptive text. If a key is renamed here without updating metric definitions, filtering by group can break. Several entries intentionally differ only by spelling style or capitalization, such as `MachineClears` and `Machine_Clears`; merging them would be a behavior change for users and metric metadata. Because 68 keys share the same spreadsheet-derived description, the file is useful for grouping but not for detailed semantic explanation of each legacy group.

## Test and Build Signals

Validation should confirm valid JSON and 138 top-level keys. Useful checks are that `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group` remain present, that all `tma_*_group` contributor names are preserved, and that metric-generation tooling can resolve group descriptions without warnings. Runtime signals are visible in `perf list --metrics` or equivalent metric listings, where SkylakeX metrics should appear under these group labels with the expected descriptions.
