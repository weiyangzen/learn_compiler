# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/metricgroups.json

## Purpose

This JSON file documents Granite Rapids perf metric group names. It is a dictionary from group identifier to human-readable description. The groups are used by the Granite Rapids metrics catalog to organize metrics for discovery, selection, and Top-Down Microarchitecture Analysis workflows.

The file does not define event encodings or metric formulas. Its purpose is to make group names meaningful when users inspect perf metric groups or select a group of metrics by name.

## Important APIs/Data Structures

The top-level structure is a JSON object with 143 group-name keys. Each value is a string description.

Important group families include:

- General analysis groups such as `Backend`, `Frontend`, `Mem`, `MemoryBW`, `MemoryLat`, `Power`, `SoC`, `Summary`, `Server`, and `HPC`.
- Top-Down hierarchy groups such as `TopdownL1` through `TopdownL6` and `TmaL1` through `TmaL3mem`.
- Generated-style Top-Down groups such as `tma_L1_group`, `tma_L2_group`, `tma_frontend_bound_group`, `tma_backend_bound_group`, `tma_memory_bound_group`, and more specific category groups.
- Issue-related groups such as `tma_issue2P`, `tma_issueBM`, `tma_issueBW`, `tma_issueFB`, `tma_issueLat`, `tma_issueMC`, `tma_issueMS`, `tma_issueSyncxn`, and `tma_issueTLB`.
- Workload and bottleneck taxonomy groups such as `BvBC`, `BvBO`, `BvCB`, `BvFB`, `BvIO`, `BvMB`, `BvML`, `BvMS`, `BvMT`, `BvOB`, and `BvUW`.

Most values are descriptions such as "Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet", "Metrics for top-down breakdown at level N", "Metrics contributing to ... category", or "Metrics related by the issue $...".

## Control Flow

There is no control flow in the file. The usage flow is name-based:

1. Perf loads the metric group descriptions for the Granite Rapids model.
2. Metrics in `gnr-metrics.json` list one or more semicolon-separated group names in `MetricGroup`.
3. Perf can display group descriptions during metric discovery and can use group names to select related metrics.

The object keys are the stable integration surface. The descriptions affect usability and documentation, not counter programming.

## Dependencies

This file depends on the group names used by `gnr-metrics.json`. A group documented here is useful only if metrics reference it, and a group used by metrics should ideally have a matching description here.

It also depends on perf's metric group handling and on the Top-Down Microarchitecture Analysis naming convention used by the Granite Rapids metric set.

## Integration Points

The primary integration point is perf's metric discovery and grouping UI. Group names in this file correspond to `MetricGroup` tokens in the Granite Rapids metric catalog. Users can select groups such as memory, power, server, Top-Down levels, or specific `tma_*` categories instead of listing each metric individually.

The file also serves as local documentation for generated or abbreviated group identifiers. This is especially important for issue groups and bottleneck labels whose names are compact and not self-explanatory.

## Risks

The main risk is drift between this file and `gnr-metrics.json`. If a metric references an undocumented group, users lose description context. If this file documents a group no metric uses, group listings can become confusing or stale.

Descriptions are broad and many are repeated. That is acceptable for generated Top-Down categories, but it limits diagnostic value if a user expects a group description to distinguish closely related categories.

Because values are plain strings, schema validation can catch malformed JSON but not semantic issues such as misspelled group names, mismatched capitalization, or outdated Top-Down category wording.

## Test/Build Signals

`jq` parses the file as an object with 143 keys. Useful validation signals include successful perf metric generation, no parser errors for the metric group object shape, and consistency checks between `MetricGroup` tokens in `gnr-metrics.json` and keys in this file.

Runtime signals include `perf list` or metric-group listing output showing Granite Rapids group descriptions and `perf stat -M <group>` accepting representative documented groups on supported hardware. Since this file carries descriptions only, correctness is best tested together with the metric catalog that references these group names.
