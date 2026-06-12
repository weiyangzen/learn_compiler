# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/metricgroups.json

## Purpose

`metricgroups.json` defines the metric group description catalog for Rocket Lake PMU metrics in Linux `perf`. It maps group identifiers to short user-facing descriptions so generated metric tables can organize and explain metric groups.

The file is pure metadata. It does not define raw events, counters, or metric formulas.

## Important APIs/Data Structures

The file is a single JSON object with 138 string keys and string values.

Keys include legacy or display-oriented groups such as `Backend`, `BadSpec`, `Branches`, `CacheHits`, `Frontend`, `MemoryBW`, `MemoryBound`, `Pipeline`, `Retire`, `Summary`, and `TopdownL1` through `TopdownL6`. It also includes generated TMA-style groups such as `tma_backend_bound_group`, `tma_frontend_bound_group`, `tma_memory_bound_group`, `tma_ports_utilized_3m_group`, and issue tags like `tma_issueBW`, `tma_issueTLB`, and `tma_issueSyncxn`.

Most values are `Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet`. Top-down level groups use more specific descriptions such as `Metrics for top-down breakdown at level 1`.

## Control Flow

There is no executable control flow. Perf's metric-generation path reads this JSON object as auxiliary metadata while processing Rocket Lake metric definitions. When a metric references a group name, the matching key in this file supplies the description used by generated output and user-facing metric listings.

Runtime behavior is data-driven: commands that list or explain metrics can display these group names and descriptions after the PMU event and metric tables are generated.

## Dependencies

This file depends on the perf PMU metric-group JSON convention and on consistent group names across Rocket Lake metric definitions. It is coupled to the Rocket Lake metric files by shared string identifiers even though it does not reference formulas directly.

The descriptions also depend on Intel Top-down Microarchitecture Analysis naming conventions. Changes in TMA categories or group names require synchronized updates here and in the metric definitions that reference the groups.

## Integration Points

The main integration point is perf PMU event and metric table generation. The resulting metadata is used by `perf list --metrics` style output, generated documentation, and any tooling that groups metrics by category.

The catalog connects raw event files such as `frontend.json`, `memory.json`, `cache.json`, `floating-point.json`, and `pipeline.json` to higher-level categories including frontend, backend, memory, branch, floating-point, top-down levels, issue tags, and platform-oriented groupings.

## Risks

The main risk is drift between this catalog and metric definitions. A missing or misspelled group key may not break JSON parsing, but it can leave metrics ungrouped or poorly described.

Naming duplication is also a risk. Related names such as `MemoryBW` and `Memory_BW`, `MachineClears` and `Machine_Clears`, or `TopdownL1` and `tma_L1_group` may be intentional compatibility aliases; divergent descriptions or inconsistent use can confuse users.

Because most descriptions are generic, the file helps organize metrics but does not provide detailed diagnostic guidance. Downstream tools should not assume every value is a precise explanation of the group.

## Test/Build Signals

Useful signals include JSON syntax validation, successful perf PMU metric table generation, and checks that every Rocket Lake metric group referenced by metric definitions has a matching key in this file. User-facing validation should inspect generated metric listings to ensure top-down, memory, frontend, backend, issue, and TMA groups display with expected names and descriptions.
