# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/metricgroups.json

## Purpose

`metricgroups.json` is the Arrow Lake metric-group description map for Linux `perf`. Unlike the event files in this directory, it is a JSON object rather than an array. Each key is a metric group name and each value is the human-readable group description shown by perf tooling.

The file contains 148 group descriptions for top-down analysis, bottleneck categories, legacy group names, issue tags, and domain labels such as memory, frontend, backend, branches, FLOPs, power, and SoC.

## Important APIs and Data Structures

The entire file is a dictionary:

- Key: metric group identifier, for example `TopdownL1`, `Backend`, `MemoryBW`, `Flops`, `tma_backend_bound_group`, `tma_issueBW`, or `tma_L3_group`.
- Value: user-facing description string, usually `Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet`, `Metrics for top-down breakdown at level N`, `Metrics contributing to ... category`, or `Metrics related by the issue $...`.

The group-name taxonomy includes:

- 6 `TopdownL*` groups for top-down breakdown levels.
- 6 `tma_L*_group` aliases for top-down hierarchy levels.
- 69 `tma_*` groups, including category groups and issue groups.
- 12 `Bv*` bottleneck-view style names.
- 61 legacy or domain-oriented names such as `Backend`, `Frontend`, `Mem`, `MemoryBW`, `Branches`, `Flops`, `Power`, `SoC`, `Summary`, and `Server`.

There are no `MetricName`, `MetricExpr`, `EventName`, or `Unit` fields because this file describes groups, not events or metric formulas.

## Control Flow

There is no executable control flow. The perf tooling uses this file as metadata:

1. Parse the JSON object during pmu-events generation.
2. Attach descriptions to metric groups referenced by Arrow Lake metric definitions.
3. Display group names and descriptions in metric-listing or help output.
4. Preserve the names as selection handles for users who ask perf to collect a metric group.

The only effective lookup flow is key-based: a metric's `MetricGroup` value can match a key in this file to get a description.

## Dependencies

This file depends on the metric definitions in the same Arrow Lake PMU event set using matching `MetricGroup` names. It also depends on perf's support for `metricgroups.json` as an object-shaped metadata file.

The descriptions reference the Top-down Microarchitecture Analysis Metrics spreadsheet as the source taxonomy, but this JSON only stores the group labels and descriptions; formulas live in metric JSON files elsewhere in the same architecture directory.

## Integration Points

The main integration point is perf's metric discovery UI. Group descriptions make `perf list --details`, metric group listings, and group-based metric selection easier to understand.

The group keys are integration contracts with metric files. If a metric uses `MetricGroup: tma_backend_bound_group` or `MetricGroup: TopdownL1`, this file provides the label text that explains that group. Conversely, a key in this file without matching metric usage is harmless but may be dead metadata.

## Risks

Because the file is object-shaped, tooling that assumes every PMU JSON file is an array of event descriptors will fail. This is a concrete difference from the five event files in this work item.

Renaming group keys is risky even though no raw hardware events change. Group keys are user-facing selection names and may be referenced by metrics, scripts, documentation, or dashboards.

Many values are intentionally generic. That keeps the file compact but means incorrect or stale group membership in metric files may not be obvious from this file alone.

Case and spelling matter. Similar names such as `TopdownL1`, `tma_L1_group`, `MemoryBW`, `Memory_BW`, `MachineClears`, and `Machine_Clears` likely exist for compatibility or taxonomy reasons and should not be casually deduplicated.

## Test and Build Signals

Useful signals include:

- `jq 'to_entries | length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/metricgroups.json` reports 148 group descriptions.
- The top-level JSON value is an object, not an array.
- All values are description strings.
- The key distribution includes 69 `tma_*` groups, 6 `TopdownL*` groups, 12 `Bv*` groups, and 61 other legacy/domain groups.
- Perf tools generation should accept this file as metric-group metadata and should not try to parse it as PMU event descriptors.
- Runtime smoke checks on matching builds would include perf listing Arrow Lake metric groups with descriptions for groups such as `TopdownL1`, `MemoryBW`, `Flops`, and `tma_backend_bound_group`.
