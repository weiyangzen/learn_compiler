# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/metricgroups.json

## Purpose

This JSON object defines Lunar Lake metric group names and their human-readable descriptions for the Linux `perf` PMU events database. It is metadata rather than a counter list: the keys are group identifiers used by metrics, and the values describe what those groups mean when `perf list` or metric documentation presents grouped top-down analysis categories.

The file focuses on Intel Top-down Microarchitecture Analysis group taxonomy. Most entries point back to the Top-down Microarchitecture Analysis Metrics spreadsheet, while selected entries describe explicit hierarchy levels such as `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group`.

## Important APIs/data structures

The entire file is a single JSON object mapping string group names to string descriptions. Important key families include generic groups such as `Backend`, `Frontend`, `MemoryBound`, `Retire`, `Pipeline`, `Flops`, `Branches`, and `Summary`; hierarchy groups such as `TopdownL1`, `TopdownL2`, `TopdownL3`, `TopdownL4`, `TopdownL5`, `TopdownL6`; lowercase TMA hierarchy groups such as `tma_L1_group` through `tma_L6_group`; category contribution groups such as `tma_backend_bound_group`, `tma_bad_speculation_group`, `tma_frontend_bound_group`, `tma_memory_bound_group`, and `tma_retiring_group`; and issue-oriented tags such as `tma_issueBW`, `tma_issueLat`, `tma_issueTLB`, and `tma_issueRFO`.

There are no event encodings, counters, masks, units, or formulas in this file. The key/value map is the data structure that downstream tooling needs.

## Control flow

There is no runtime control flow inside the file. The effective control flow is data-driven: the perf PMU event ingestion path reads this JSON object, associates metric `MetricGroup` references from other architecture files with descriptions in this map, and later exposes those descriptions through generated perf metadata and user-facing listing/help paths.

Because this file is a map rather than an array, consumers must treat object keys as identifiers. Ordering is not semantically important, although keeping stable ordering helps reviews.

## Dependencies

The file depends on the schema conventions used by `tools/perf/pmu-events`: valid JSON, string keys, and string values. It implicitly depends on other Lunar Lake metric files that refer to these group names, even though those files are not part of this work item. The naming also depends on Intel TMA terminology: group names like `tma_ports_utilization_group`, `tma_fetch_latency_group`, and `tma_machine_clears_group` are only useful if metrics use matching identifiers.

## Integration points

The main integration point is perf's PMU event table generation and listing pipeline. Metric definitions can refer to these group names so that generated tables and `perf list --details` style views can show coherent categories. The file also provides a shared vocabulary for top-down reports, issue categories, and grouped metrics on Lunar Lake.

This metadata integrates with the architecture directory `arch/x86/lunarlake`, not with a runtime kernel driver. It affects discoverability and organization of performance metrics rather than hardware programming directly.

## Risks

The highest risk is identifier drift. A typo in a group key can silently make a metric group appear without the intended description, or leave an unused description in this file. Duplicate concepts with different spellings, such as mixed generic and `tma_..._group` naming, can also make maintenance harder.

Another risk is stale descriptions. Many values are generic references to a spreadsheet rather than detailed explanations, so users may see little context unless the consuming UI or related metric definitions add more detail. Since the file has no schema-enforced relationship to metric definitions, validation must catch JSON syntax and cross-reference issues elsewhere.

## Test/build signals

Useful validation signals are successful JSON parsing with `jq`, successful perf PMU event table generation, and `perf list` output that shows Lunar Lake metric groups without missing or malformed group descriptions. A focused check for this file is that it parses as one JSON object whose values are all strings.

For this work item, `jq` successfully parsed the file during inspection.
