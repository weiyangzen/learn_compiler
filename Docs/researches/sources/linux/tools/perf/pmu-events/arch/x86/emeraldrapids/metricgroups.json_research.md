# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/metricgroups.json

## Purpose

`metricgroups.json` defines the human-readable metric group catalog for the Emerald Rapids x86 PMU event set used by Linux `perf`. It maps group names to short descriptions so generated perf metric tables can attach explanatory text to metric groups referenced by Emerald Rapids metric definitions.

This file is pure metadata. It does not define raw hardware events or formulas; instead it supplies the group namespace for top-down microarchitecture analysis, memory, branch, frontend/backend, power, OS, server, and issue-oriented metric buckets.

## Important APIs/Data Structures

The file is a single JSON object with string keys and string values.

- Keys are metric group identifiers such as `Backend`, `Frontend`, `Pipeline`, `TopdownL1`, `tma_backend_bound_group`, and `tma_issueBW`.
- Values are descriptions shown to tools or users, mostly `Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet`.
- The file contains 143 group entries.
- It includes both legacy/display-style names (`Backend`, `BadSpec`, `MemoryBW`, `Retire`) and generated TMA-style group names (`tma_L1_group`, `tma_mem_latency_group`, `tma_ports_utilized_3m_group`).
- Top-down level groups are represented in two naming styles: `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group`.

There are no functions or classes in this file. The effective data contract is the PMU events JSON schema expected by perf's metric-generation tooling: a dictionary from metric group name to description.

## Control Flow

At build or generation time, perf tooling reads this JSON object as auxiliary metadata while processing PMU metrics for the Emerald Rapids architecture. Each key can be matched against metric definitions that list the corresponding group. The value becomes descriptive text for that group in generated tables or user-facing output.

Runtime control is data-driven:

1. The perf PMU event build process selects the Emerald Rapids event directory.
2. Metric definitions that reference group names are loaded from the architecture's PMU event data.
3. `metricgroups.json` supplies labels/descriptions for those group identifiers.
4. Generated perf metadata can expose the groups through commands that list or explain metrics.

## Dependencies

This file depends on the broader perf PMU event JSON format, especially the convention that architecture-specific directories can include `metricgroups.json` next to event and metric JSON files. It is coupled to other Emerald Rapids metric files by shared group names, even though those files are not modified here.

The descriptions refer to the Top-down Microarchitecture Analysis Metrics spreadsheet as the source for most group assignments. That source relationship matters because changes to Intel TMA categories or group naming can require synchronized updates to this metadata.

## Integration Points

The main integration point is the perf PMU event table generation path. Consumers use this file to resolve group metadata for Emerald Rapids metrics, making it part of the architecture-specific perf event database.

Practical integration points include:

- `perf list` or generated metric listings that display metric groups.
- Metric documentation generated from PMU event JSON.
- TMA metric categories whose group names match entries like `tma_frontend_bound_group`, `tma_memory_bound_group`, or `tma_retiring_group`.
- Issue-oriented group names such as `tma_issueBW`, `tma_issueTLB`, and `tma_issueSyncxn`, which connect related metrics around a diagnostic issue tag.

## Risks

The main risk is drift between this group catalog and the metric definitions that reference it. A typo or missing key would not necessarily break JSON parsing, but it could leave a metric group without a useful description or make grouped listing output inconsistent.

There is also naming duplication risk. Several concepts appear in multiple styles, such as `MemoryBW` and `Memory_BW`, `MachineClears` and `Machine_Clears`, or `TopdownL1` and `tma_L1_group`. These may be intentional compatibility aliases, but accidental divergence between aliases can confuse users and generated documentation.

Because most descriptions are generic, the file is useful for grouping but not for detailed explanation. If downstream tools assume descriptions are specific, many entries will provide low diagnostic value.

## Test/Build Signals

Useful validation signals are:

- JSON syntax validation, for example `jq . sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/metricgroups.json`.
- Checking that every metric group referenced by Emerald Rapids metric definitions has a matching key in this file.
- Running perf PMU event table generation and confirming no warnings about unknown or missing metric groups.
- Inspecting generated `perf list --metrics` style output on a build that includes Emerald Rapids PMU data to ensure groups display with expected names and descriptions.
