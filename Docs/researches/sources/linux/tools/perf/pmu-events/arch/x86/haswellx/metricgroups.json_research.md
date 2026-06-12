# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/metricgroups.json

## Purpose

`metricgroups.json` maps Haswell-X metric group identifiers to human-readable descriptions. It gives perf grouping metadata for metrics defined in `hsx-metrics.json`, especially the top-down microarchitecture hierarchy and domain-oriented groups such as memory, power, frontend, backend, pipeline, SoC, and summary diagnostics.

## Important APIs and Data Structures

- The file is a JSON object with 124 string keys.
- Each key is a metric group name and each value is the description shown or used by perf tooling.
- Broad group names include `Backend`, `Frontend`, `Mem`, `MemoryBW`, `MemoryBound`, `MemoryLat`, `Offcore`, `Pipeline`, `Power`, `Retire`, `SMT`, `SoC`, and `Summary`.
- Top-down hierarchy groups include `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group`.
- Specific contributor groups include names such as `tma_backend_bound_group`, `tma_frontend_bound_group`, `tma_memory_bound_group`, `tma_fetch_latency_group`, `tma_fetch_bandwidth_group`, `tma_l1_bound_group`, `tma_l3_bound_group`, `tma_ports_utilization_group`, `tma_ports_utilized_0_group`, `tma_ports_utilized_3m_group`, `tma_dram_bound_group`, `tma_dtlb_load_group`, `tma_dtlb_store_group`, and `tma_machine_clears_group`.
- Issue tags such as `tma_issueBW`, `tma_issueFB`, `tma_issueLat`, `tma_issueL1`, `tma_issueMC`, `tma_issueMS`, `tma_issueRFO`, `tma_issueSyncxn`, and `tma_issueTLB` group related metrics by optimization concern.

## Control Flow

There is no executable control flow. Perf parses this object during PMU event table generation and associates these descriptions with metrics whose `MetricGroup` fields reference the keys. A single metric can reference multiple groups by using semicolon-separated names in `hsx-metrics.json`; perf then uses this mapping to organize and describe related metrics.

## Dependencies

The key names must remain synchronized with the semicolon-separated group names used by `hsx-metrics.json`. The file also depends on perf's metric group parser and JSON object handling. Because most generic values say they come from the top-down microarchitecture analysis spreadsheet, the semantic link is between the group key and the metrics that reference it, not just the repeated description text.

## Integration Points

The mapping integrates with `perf list`, `perf stat -M`, and any automation that selects metrics by group rather than by individual metric name. It provides the user-facing organization layer for Haswell-X top-down metrics, summary metrics, power/SoC metrics, memory-bandwidth metrics, and issue-focused optimization groups.

## Risks

Missing, misspelled, or stale group names reduce discoverability and can fragment related metrics across inconsistent categories without breaking raw event measurement. Since descriptions are often generic, it is possible to add a syntactically valid group that gives little practical context. Drift from `hsx-metrics.json` is the main maintenance risk: a metric can reference a group that has no description, or this file can retain groups that no metric uses.

## Test and Build Signals

Validation should include JSON parsing and successful PMU metric group table generation. A useful consistency check is to split every `MetricGroup` value in `hsx-metrics.json` on semicolons and compare the resulting group names against keys in this file. Runtime signals include `perf list` showing Haswell-X metric group descriptions and successful selection or display of representative groups such as `TopdownL1`, `TopdownL4`, `Backend`, `Frontend`, `MemoryBound`, `MemoryBW`, `Power`, and `Summary`.
