# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/metricgroups.json

## Purpose

This file maps BroadwellX metric group names to human-readable descriptions. It is a JSON object, not an array, and functions as documentation and grouping metadata for perf metrics. The entries describe group labels used by `bdx-metrics.json`, including top-down hierarchy groups, domain groups, and issue-oriented groups.

## Important APIs/data structures

The top-level JSON object uses group names as keys and descriptions as values. Representative key families include:

- General top-down/domain groups: `Backend`, `Frontend`, `BadSpec`, `Retire`, `Mem`, `Compute`, `Branches`, `Pipeline`, `Summary`.
- Top-down levels: `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group`.
- Category groups: `tma_backend_bound_group`, `tma_frontend_bound_group`, `tma_memory_bound_group`, `tma_core_bound_group`, `tma_retiring_group`, and many more `tma_*_group` entries.
- Issue groups: `tma_issueBM`, `tma_issueBW`, `tma_issueFB`, `tma_issueLat`, `tma_issueTLB`, and related labels.

Most values state that the group comes from the Top-down Microarchitecture Analysis Metrics spreadsheet, while top-down level and category groups provide direct descriptions such as metrics contributing to a specific category.

## Control flow

There is no executable flow. perf or pmu-events generation reads the object as a lookup table. When metrics declare a semicolon-separated `MetricGroup` in `bdx-metrics.json`, these keys provide descriptions for group display, listing, and navigation.

## Dependencies

The file depends on exact string matching with `MetricGroup` values in `bdx-metrics.json`. It also depends on perf's expectation that metric group metadata is a JSON object mapping group name to description. The semantics of the group names depend on the BroadwellX top-down metric taxonomy.

## Integration points

The main integration point is with `bdx-metrics.json`: group labels in metric records should be covered here when a descriptive group entry is desired. It also integrates with user-visible perf commands that list metric groups or show group descriptions, making it documentation as well as metadata.

## Risks

The principal risk is group drift. If a metric uses a group name not present here, perf may still evaluate the metric but group documentation and discoverability are weaker. If a key is renamed here without updating metric records, the description becomes orphaned. Duplicate concepts also exist in legacy and generated naming styles, for example `TopdownL*` and `tma_L*_group`, so maintenance should avoid accidentally deleting aliases that metrics still use.

Because values are descriptions, typographical mistakes do not break JSON parsing or metric execution but can degrade user-facing output.

## Test/build signals

Validation should parse the file as a JSON object and compare keys against distinct `MetricGroup` tokens extracted from `bdx-metrics.json`. pmu-events generation should succeed, and `perf list metricgroup` or equivalent listing output should show BroadwellX group descriptions. A useful static signal is that all generated `tma_*_group` labels used by metrics have corresponding entries here.
