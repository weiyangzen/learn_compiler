# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/metricgroups.json

## Purpose

This file defines metric group names and descriptions for the Jaketown PMU event database. Unlike the event JSON files, it does not describe raw hardware events. It maps group identifiers to human-readable group descriptions so perf can organize metrics and event-derived formulas into categories.

The file has 117 group entries, covering legacy/top-down labels such as `Backend`, `Frontend`, `Mem`, and `Pipeline`, level-oriented top-down groups such as `TopdownL1`, and generated-style category groups such as `tma_backend_bound_group`.

## Important APIs/data structures

The top-level structure is a JSON object whose keys are group names and whose values are description strings. Important key families include:

- Broad domain names: `Backend`, `BadSpec`, `Branches`, `Compute`, `Frontend`, `Mem`, `Offcore`, `Pipeline`, `Power`, `Server`, and `Summary`.
- Memory and cache-oriented names: `BigFootprint`, `CacheHits`, `CacheMisses`, `L2Evicts`, `MemOffcore`, `MemoryBW`, `MemoryBound`, `MemoryLat`, `MemoryTLB`, and `Snoop`.
- Top-down hierarchy names: `TopdownL1` through `TopdownL6`, plus `tma_L1_group` through `tma_L6_group`.
- TMA category names: examples include `tma_backend_bound_group`, `tma_frontend_bound_group`, `tma_memory_bound_group`, `tma_ports_utilization_group`, and `tma_retiring_group`.
- Issue tags: names such as `tma_issueBM`, `tma_issueFB`, `tma_issueLat`, and `tma_issueTLB`.

The value strings are descriptions only. Most entries use the repeated description `Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet`, while the top-down and TMA entries use more specific category descriptions.

## Control flow

There is no executable control flow. The effective data flow is:

1. Perf's PMU event tooling reads the object as a group-name dictionary.
2. Metric definitions elsewhere can reference these group names.
3. User-facing commands and generated tables can display the associated description when presenting metric groups.

This file should therefore be treated as a lookup table rather than as a set of event definitions.

## Dependencies

The file depends on consumers accepting a JSON object rather than a top-level array. It also depends on stable naming conventions shared by Jaketown metric definitions and perf's metric grouping logic. Names are case-sensitive and include both older mixed-case labels and newer `tma_*` identifiers, so downstream code must not normalize them destructively.

## Integration points

This file is an index layer for metric presentation across the Jaketown PMU event set. It integrates with event and metric definitions that use group names such as `MemoryBound`, `MachineClears`, `PortsUtil`, or `tma_machine_clears_group`.

The group names also provide semantic bridges to the event files in this work item: `Mem`, `MemOffcore`, and `Offcore` relate to `memory.json`; `Pipeline`, `Branches`, `BrMispredicts`, `PortsUtil`, `Retire`, and `MachineClears` relate to `pipeline.json`; `Prefetches`, `LockCont`, and privilege-cycle grouping can relate to `other.json`; uncore cache and ring events can be surfaced under memory, cache, server, or SoC-oriented groups.

## Risks

The main risk is name drift. If metric definitions reference a group not present here, or if a key is renamed for style consistency, user-facing grouping can break even though raw events still parse. The file also contains near-duplicate conceptual names such as `MachineClears` and `Machine_Clears`, so cleanup work could accidentally remove a name that is still referenced.

Because the values are descriptive text, schema validation may pass even when a description is misleading. Another risk is assuming every key maps directly to an event family; many entries are high-level categories, not event prefixes.

## Test/build signals

The file parses as valid JSON with `jq empty` and contains 117 keys. Useful validation signals include successful PMU event table generation, metric group references resolving without warnings, and perf output showing readable descriptions for both legacy group names and `tma_*` category groups.
