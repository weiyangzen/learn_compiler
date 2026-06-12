# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/metricgroups.json

## Purpose

`metricgroups.json` defines the Alder Lake metric group description map used by perf to label and explain groups of derived metrics. Unlike the event files in this directory, it is not an array of PMU event encodings; it is a JSON object mapping group names to human-readable descriptions.

The file contains 148 group keys. It provides taxonomy for top-down analysis, bottleneck categories, memory groups, branch groups, floating-point groups, power groups, SoC groups, and many `tma_*` metric-group aliases used by Alder Lake metric definitions.

## Important APIs and Data Structures

The data structure is a single JSON object:

- Keys are metric group identifiers such as `TopdownL1`, `TopdownL2`, `TmaL1`, `MemoryBW`, `MemoryLat`, `Flops`, `Branches`, `Frontend`, `Backend`, `Power`, `SoC`, and `tma_backend_bound_group`.
- Values are short group descriptions shown by perf's metric listing and group discovery paths.

Most legacy-style group names have the value `Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet`. Top-down level groups use descriptions such as `Metrics for top-down breakdown at level 1`. The `tma_*_group` keys describe which metric category they contribute to, and `tma_issue*` keys describe issue-oriented metric relations.

## Control Flow

This file is declarative metadata. The flow is:

1. Perf's pmu-events generation reads the JSON object.
2. Group descriptions are associated with metric group names used by Alder Lake metric files.
3. When users list metrics or metric groups, perf can display these descriptions.
4. When users request a metric group, the group key is matched against `MetricGroup` fields in metric definitions.

There are no event encodings, counters, PMU units, or runtime counting controls in this file.

## Dependencies

The file depends on metric definitions using the same group names, especially in Alder Lake metric files such as `adl-metrics.json`. If a group name appears here but is not used by any metric, it is only descriptive dead metadata; if a metric uses a group not defined here, perf may still collect the metric but loses the curated group description.

It also depends on perf tooling treating this file as a key/value object rather than an event array. Applying event-file assumptions such as `EventName` or `Unit` would be incorrect.

## Integration Points

The primary integration point is perf's metric discovery UI: `perf list`, metric group summaries, and user selection by group. Names such as `TopdownL1`, `TopdownL2`, `MemoryBound`, `Flops`, and `Power` are part of the command-line user experience.

The group taxonomy integrates with top-down methodology. Both old group aliases (`Backend`, `BadSpec`, `MemoryBW`) and newer `tma_*_group` names coexist, so external scripts may rely on either spelling.

## Risks

The main risk is name drift between this description map and actual `MetricGroup` values. A typo does not break JSON parsing, but it can make groups harder to discover or describe.

Because many values are generic spreadsheet-origin descriptions, they provide limited validation of intent. Reviewers need to check key names against metrics, not just value text.

Changing or removing legacy aliases can break scripts that select metric groups by name. Adding a new metric group without updating this map may reduce user-facing documentation quality.

## Test and Build Signals

Useful validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/metricgroups.json` succeeds.
- The top-level JSON type is `object`, not `array`.
- The object has 148 keys.
- Representative keys include `TopdownL1`, `TopdownL6`, `MemoryBound`, `Flops`, `Power`, `SoC`, and `tma_backend_bound_group`.
- Perf generation should parse the group-description object separately from event arrays.
- Runtime smoke checks should show useful group descriptions when listing Alder Lake metrics and metric groups.
