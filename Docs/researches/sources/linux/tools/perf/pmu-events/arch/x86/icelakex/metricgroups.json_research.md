# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/metricgroups.json

## Purpose

This file maps Ice Lake Xeon metric group names to user-facing group descriptions. It is a JSON object with 139 keys. The keys are group identifiers used by metric records, and the values explain what kind of metrics each group contains.

Most descriptions come from the Top-down Microarchitecture Analysis metrics spreadsheet. Additional entries describe top-down hierarchy levels, category-specific `tma_*_group` groupings, and issue tags such as `tma_issueBW` or `tma_issueTLB`.

## Important APIs and Data Structures

The top-level structure is an object rather than an array. Each property name is a metric group token, and each string value is its description. Representative groups include:

- broad domains such as `Backend`, `Frontend`, `Mem`, `Power`, `SoC`, `Server`, `Offcore`, `Pipeline`, and `Summary`;
- performance-analysis themes such as `MemoryBW`, `MemoryLat`, `MemoryTLB`, `Branches`, `BrMispredicts`, `FetchBW`, `FetchLat`, `PortsUtil`, `Flops`, and `CacheMisses`;
- top-down levels `TopdownL1` through `TopdownL6`;
- parallel lower-case group aliases `tma_L1_group` through `tma_L6_group`;
- category groups such as `tma_backend_bound_group`, `tma_memory_bound_group`, `tma_fetch_latency_group`, and `tma_branch_mispredicts_group`;
- issue tags such as `tma_issueComp`, `tma_issueLat`, `tma_issueRFO`, and `tma_issueTLB`.

This file does not define metrics. It defines the vocabulary used by `MetricGroup` fields in metric JSON files.

## Control Flow

There is no executable control flow. The data flow is:

1. Perf loads metric definitions that contain `MetricGroup` strings.
2. Perf loads this group-description mapping.
3. When listing or presenting metrics, perf matches group tokens from metrics to object keys in this file.
4. The matching description is displayed or used to organize metric output.

Semicolon-separated group lists in metric records can reference multiple keys from this object.

## Dependencies

The main dependency is string consistency with metric records such as those in `icx-metrics.json`. Group keys must exactly match `MetricGroup` tokens.

The file also depends on perf's PMU events parser supporting object-form group descriptions for this architecture. Unlike event JSON files, it does not use fields like `EventName`, `MetricName`, or `MetricExpr`.

## Integration Points

This mapping integrates with perf metric listing, help text, and group selection. Users benefit when group names have meaningful descriptions, especially for dense top-down metric sets.

It also acts as documentation glue for Intel top-down methodology. It connects abbreviated group names, level names, and category group names to explanations so users can navigate from high-level groups to more specific bottleneck categories.

The file is indirectly tied to every metric that mentions these groups. For example, `icx-metrics.json` uses groups such as `Power`, `SoC`, `Mem`, `MemoryBW`, `TopdownL4`, `tma_L4_group`, and many category-specific `tma_*_group` keys.

## Risks

The mapping is entirely string-based. A group key typo in this file or in a metric's `MetricGroup` field can produce missing descriptions or orphaned group names without breaking JSON syntax.

Several names are near-duplicates or compatibility variants, such as `MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`, or `MemoryLat` and `Memory_Lat`. This can be intentional for compatibility but raises maintenance risk because similar labels may diverge.

Most broad groups share the same generic spreadsheet-origin description, which is correct as provenance but less useful diagnostically than category-specific wording. Users may not understand the distinction between closely related groups without inspecting the metric names themselves.

Removing or renaming a key can affect user workflows that request metric groups by name, even if all underlying metric formulas remain unchanged.

## Test and Build Signals

Syntax validation is straightforward: `jq empty sources/linux/tools/perf/pmu-events/arch/x86/icelakex/metricgroups.json`.

Higher-value validation should compare group tokens used by metrics against keys in this mapping and report missing or unused group descriptions. Perf's metric listing should show group descriptions for Ice Lake Xeon metrics without parser warnings.

Runtime validation is mostly presentation-oriented: group listing and group-based metric selection should continue to work for broad groups, top-down levels, and category-specific `tma_*` groups.
