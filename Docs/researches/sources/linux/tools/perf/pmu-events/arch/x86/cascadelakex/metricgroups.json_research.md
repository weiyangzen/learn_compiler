# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/metricgroups.json

## Purpose
This JSON object defines 138 metric-group descriptions for the Cascadelake-X perf PMU event set. It is descriptive metadata rather than executable logic: group names such as `Backend`, `Frontend`, `Pipeline`, `TopdownL1`, and `tma_retiring_group` give perf a stable vocabulary for organizing derived metrics and showing readable group descriptions.

## Important APIs/data structures
- Top-level data structure: JSON object whose keys are metric group identifiers and whose values are string descriptions.
- The file contains broad top-down analysis groups, including `Backend`, `BadSpec`, `Frontend`, `Retire`, `Summary`, and `Pipeline`.
- It also contains level-specific top-down aliases, including `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group`.
- The `tma_*_group` keys describe category-specific Top-down Microarchitecture Analysis buckets such as `tma_backend_bound_group`, `tma_memory_bound_group`, `tma_ports_utilization_group`, and `tma_store_bound_group`.
- Several `tma_issue*` keys describe issue labels used to relate metrics to particular bottleneck hints.

## Control flow
There is no runtime control flow in this file. The effective flow is data ingestion: perf's PMU event tooling parses the object, registers each group-name to description mapping for the Cascadelake-X event map, and uses those descriptions when presenting metric groups or grouping metric output.

## Dependencies
- Depends on valid JSON object syntax; this file deliberately uses an object shape, not the event-array shape used by neighboring event files.
- Depends on metric definitions in the same Cascadelake-X event set using matching group names in their metric metadata.
- Depends on group key stability because group names are user-facing selectors and may be referenced by generated metric tables, documentation, scripts, or `perf list` output.
- The descriptions depend conceptually on the Top-down Microarchitecture Analysis metric spreadsheet cited repeatedly by the values.

## Integration points
- Integrates with Cascadelake-X metric files that assign metrics to `TopdownL*`, `tma_*`, `Pipeline`, `MemoryBound`, `HPC`, and related groups.
- Feeds perf metric discovery and help output by giving group identifiers readable descriptions.
- Sits under `arch/x86/cascadelakex`, so the data applies to the Cascadelake-X PMU model selection rather than to every x86 CPU.

## Risks
- Renaming or deleting a key can orphan metric references while still leaving the JSON syntactically valid.
- Adding a description here without a corresponding metric group creates dead metadata that may confuse maintainers.
- Description changes can alter user-visible help/list output and could affect tests that compare generated perf text.
- The file contains both legacy-looking names such as `Machine_Clears` and newer `tma_*` names; accidental consolidation could break compatibility with existing metric group references.

## Test/build signals
- `jq` should parse the file as an object with 138 keys.
- The perf PMU event generation path should accept the group-description map without treating it as an event list.
- Runtime smoke signals include `perf list` or metric help output showing expected Cascadelake-X groups such as `TopdownL1`, `Pipeline`, and `tma_backend_bound_group` with their descriptions.
