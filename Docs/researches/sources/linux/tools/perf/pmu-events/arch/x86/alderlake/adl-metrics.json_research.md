# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/adl-metrics.json

## Purpose

`adl-metrics.json` is the Alder Lake metric definition table for Linux `perf` PMU events. It is a JSON array of 332 metric objects consumed by the perf pmu-events generation pipeline so users can request derived metrics, metric groups, and top-down analysis views by name instead of manually composing raw hardware event formulas.

The file covers package/core power residency metrics, System Management Interrupt accounting, TSX transaction metrics, Atom-core top-down metrics, Core-core top-down metrics, bottleneck metrics, instruction mix metrics, memory hierarchy metrics, branch metrics, floating-point/vector metrics, system utilization metrics, and SoC metrics such as uncore frequency and package power.

## Important APIs and Data Structures

The data structure is a flat array of metric dictionaries. Every entry has `MetricName`, `MetricExpr`, and `BriefDescription`. Optional fields add display, grouping, threshold, unit, and longer documentation metadata:

- `MetricName`: public metric identifier exposed to perf metric selection, for example `C10_Pkg_Residency`, `smi_cycles`, `tma_backend_bound`, `tma_memory_bound`, and `UNCORE_FREQ`.
- `MetricExpr`: perf metric expression language formula. Expressions reference PMU events such as `cpu_core@topdown\-be\-bound@`, `cpu_atom@TOPDOWN_FE_BOUND.ALL@`, MSR events such as `msr@tsc@`, power events such as `power@energy\-pkg@`, constants like `#num_dies`, and derived metrics such as `tma_info_system_time`.
- `MetricGroup`: semicolon-separated group membership used by perf to list and select related metrics. The file includes groups such as `Power`, `smi`, `transaction`, `Default`, `TopdownL1` through deeper top-down groups, `TmaL1`, `MemoryBW`, `MemoryLat`, `Branches`, `Flops`, `SoC`, and many `tma_*_group` aliases.
- `Unit`: PMU unit selector. Most top-down entries are scoped to either `cpu_atom` or `cpu_core`; 84 entries use `cpu_atom` and 234 use `cpu_core`. The remaining entries omit `Unit` and target generic MSR, cstate, transaction, or power metrics.
- `ScaleUnit`: output scaling/display unit, commonly `100%`, but also count or ratio units such as `1SMI#`.
- `MetricThreshold`: expression that marks a metric as interesting when perf reports top-down bottlenecks.
- `DefaultMetricgroupName` and `MetricgroupNoGroup`: additional perf grouping hints, especially for default `TopdownL1` metrics.
- `PublicDescription`: longer user-facing description for selected metrics.
- `MetricConstraint`: optional scheduling/collection constraints for metrics with counter restrictions.

## Control Flow

This file has no executable control flow. Runtime behavior comes from perf's JSON ingestion and metric expression evaluation:

1. The pmu-events build tooling parses this JSON with the rest of `arch/x86/alderlake` event tables.
2. Each object is converted into a perf metric definition keyed by `MetricName`, `MetricGroup`, and optional `Unit`.
3. When a user requests a metric or metric group, perf resolves the named `MetricExpr`.
4. Referenced raw events, MSR events, power events, constants, and previously defined metrics are scheduled for collection where available.
5. Perf evaluates the expression over collected counts and applies `ScaleUnit`, grouping, and `MetricThreshold` metadata for display.

The metric expressions include conditional guards such as `if has_event(cycles\-t) else 0`, arithmetic normalization by cycle or slot denominators, `max(...)`, and references to other metrics. Atom top-down formulas commonly divide event counts by `5 * cpu_atom@CPU_CLK_UNHALTED.CORE@`; Core top-down formulas commonly divide slot categories by the sum of top-down slot events.

## Dependencies

The file depends on perf's pmu-events JSON schema and metric expression evaluator. It also depends on the Alder Lake PMU event names and aliases defined elsewhere under the same architecture family, including core, atom, MSR, cstate, power, and uncore event providers.

Important expression-level dependencies include:

- `cpu_atom@...@` events for Gracemont/Atom top-down metrics, including `TOPDOWN_FE_BOUND.*`, `TOPDOWN_BE_BOUND.*`, `TOPDOWN_BAD_SPECULATION.*`, `TOPDOWN_RETIRING.*`, and `CPU_CLK_UNHALTED.CORE`.
- `cpu_core@...@` events for Golden Cove/Core top-down metrics, including `topdown\-fe\-bound`, `topdown\-be\-bound`, `topdown\-bad\-spec`, `topdown\-retiring`, and many architectural/offcore events.
- MSR and cstate metrics such as `msr@tsc@`, `msr@aperf@`, `msr@smi@`, `cstate_core@...@`, and `cstate_pkg@...@`.
- Transactional memory events such as `cycles\-t`, `cycles\-ct`, `el\-start`, and `tx\-start`, guarded with `has_event(...)` in TSX formulas.
- Power and system constants such as `power@energy\-pkg@`, `duration_time`, `#num_dies`, and derived metrics like `tma_info_system_time`.

## Integration Points

Within the Linux tree, this file integrates with `tools/perf/pmu-events` as architecture-specific data for Alder Lake. Its metrics are expected to be generated into perf's metric tables and made visible through commands such as metric listing, metric group listing, and stat/report workflows that select metric names or groups.

The `MetricGroup` taxonomy is an integration contract with perf's UI and command-line selection model. Groups such as `Default`, `TopdownL1`, `TopdownL2`, `Power`, `transaction`, and `smi` determine what users see when asking for default metrics or focused domains. The `Unit` field is also an integration contract: Alder Lake is hybrid, so metrics must stay attached to `cpu_atom` or `cpu_core` where the formula depends on PMU-specific event naming and slot width.

Metric-to-metric references are another integration point. Higher-level bottleneck and info metrics use lower-level derived metrics, so name stability inside this file matters even when no raw event spelling changes.

## Risks

The main risk is expression drift: if a referenced raw event name, metric name, constant, or PMU unit changes, perf may fail to resolve a metric or silently omit it from collection. Hybrid CPU handling is especially sensitive because `cpu_atom` and `cpu_core` formulas use different event names and normalization models.

Several formulas divide by cycle, slot, time, or event-count denominators. Missing events are guarded in some TSX formulas with `has_event(...)`, but not every denominator is guarded in the JSON itself; perf and the surrounding event availability checks must prevent invalid or misleading output.

Group metadata is high impact despite being non-executable. Wrong `MetricGroup`, `MetricgroupNoGroup`, or `DefaultMetricgroupName` values can make metrics disappear from expected user workflows or appear in unsuitable default groups.

Threshold metadata can influence bottleneck highlighting. Incorrect thresholds do not break builds, but they can mislead performance analysis by over-reporting or under-reporting a bottleneck.

The 46 entries without `MetricGroup` are still valid metric objects, but they rely on explicit metric selection or references from other metrics rather than group discovery. Accidental omission of group metadata would reduce discoverability.

## Test and Build Signals

Useful validation signals for this file are data/schema oriented rather than unit-test oriented:

- JSON validity: `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/alderlake/adl-metrics.json` succeeds and reports 332 entries.
- Required key coverage: every entry has `BriefDescription`, `MetricExpr`, and `MetricName`.
- Optional key distribution: `MetricGroup` appears on 286 entries, `Unit` on 318 entries, `MetricThreshold` on 183 entries, and `PublicDescription` on 118 entries.
- Hybrid PMU coverage: `Unit` counts split into 84 `cpu_atom` metrics and 234 `cpu_core` metrics.
- Perf build-time generation should parse the file with the rest of `tools/perf/pmu-events`; failures would typically appear as JSON parse errors, expression parse errors, unresolved metric/event names, or generated table build failures.
- Runtime smoke signals would include `perf list` showing Alder Lake metric names/groups and `perf stat -M <metric>` resolving representative metrics such as `tma_backend_bound`, `smi_cycles`, `C10_Pkg_Residency`, and `UNCORE_FREQ` on matching hardware.
