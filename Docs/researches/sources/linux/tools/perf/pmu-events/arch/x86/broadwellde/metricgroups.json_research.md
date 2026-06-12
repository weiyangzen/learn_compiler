# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/metricgroups.json

## Purpose

`metricgroups.json` maps Broadwell-DE metric group identifiers to human-readable descriptions. It gives perf context for grouping metrics shown by `perf list`, `perf stat -M`, and top-down metric views without duplicating the full metric formulas.

## Important APIs and Data Structures

- The file is a JSON object with 124 string keys.
- Each key is a metric group name, and each value is a short group description.
- Most generic group names use the description `Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet`.
- Special top-down hierarchy groups include `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group`.
- More specific groups describe contributors to categories such as `tma_backend_bound_group`, `tma_frontend_bound_group`, `tma_memory_bound_group`, `tma_ports_utilization_group`, `tma_fp_arith_group`, `tma_dram_bound_group`, `tma_itlb_misses_group`, and `tma_machine_clears_group`.

## Control Flow

There is no executable control flow. During perf's PMU event generation, this object is parsed into group-description metadata. At runtime, metric definitions from `bdwde-metrics.json` reference these group names through semicolon-separated `MetricGroup` values, and perf uses the mapping to present group descriptions and organize related metrics.

## Dependencies

The keys must match group names used by `bdwde-metrics.json`. They also need to remain consistent with perf's expectations for top-down group naming and any scripts that compare architecture metric groups. This file depends only on JSON object syntax and perf's metric group parser.

## Integration Points

The file integrates directly with Broadwell-DE metrics and indirectly with perf documentation output. Group names organize metrics into user-facing domains such as Backend, Frontend, MemoryBound, Flops, Power, SoC, Summary, and detailed TMA categories. It is also useful for automation that asks perf for all metrics in a group rather than naming each metric explicitly.

## Risks

Missing or misspelled group keys do not necessarily break raw event measurement, but they degrade discoverability and can leave metrics without useful group descriptions. Name drift between this file and `bdwde-metrics.json` can fragment related metrics across inconsistent groups. Because many values are generic, adding a new group with a copied description may be syntactically valid but semantically unhelpful.

## Test and Build Signals

Validation signals include successful JSON parsing, generated metric group tables, and `perf list` displaying group descriptions for Broadwell-DE metrics. A useful consistency check is comparing all semicolon-separated groups referenced by `bdwde-metrics.json` against keys in this file and investigating any missing names. Runtime verification is successful selection of representative metric groups such as `TopdownL1`, `Backend`, `Frontend`, `MemoryBound`, `Power`, and `Flops`.
