# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/metricgroups.json

## Purpose

This file maps Ice Lake metric group identifiers to human-readable descriptions for Linux `perf`. It documents 138 group names used by metric records, including top-down levels, bottleneck-vocabulary groups, issue tags, subsystem groups, and per-metric contribution groups.

## Important APIs/Data Structures

The top-level structure is a JSON object rather than an array. Each key is a metric group name and each value is a short description string. Examples include broad names such as `Backend`, `Frontend`, `Mem`, `Pipeline`, `Power`, `SoC`, and `Summary`; top-down names such as `TopdownL1` through `TopdownL6` and `tma_L1_group` through `tma_L6_group`; and contribution groups such as `tma_backend_bound_group`, `tma_fetch_latency_group`, `tma_memory_bound_group`, `tma_ports_utilization_group`, and `tma_store_bound_group`.

## Control Flow

There is no executable control flow. Perf loads this object as taxonomy metadata and uses it to label or explain groups referenced from metric files. A semicolon-delimited `MetricGroup` value in `icl-metrics.json` can contain several keys from this file; display or listing code can then attach descriptions to those group labels.

## Dependencies

The file depends on the group names used by `icl-metrics.json`. It does not directly depend on raw event encodings, but its usefulness depends on the metric layer consistently using these keys. Many descriptions are generic and refer back to the Top-down Microarchitecture Analysis spreadsheet, so external semantic authority comes from Intel's metric taxonomy as encoded in the metric formulas.

## Integration Points

The main integration point is metric discovery and presentation, such as `perf list --metrics`, metric group help, and any tooling that groups metrics by names like `TopdownL1`, `MemoryBW`, `BrMispredicts`, or `tma_issueBM`. The file also helps downstream documentation or UI code distinguish high-level group aliases from generated contribution groups.

## Risks

If a `MetricGroup` name appears in `icl-metrics.json` but is missing here, perf can still potentially evaluate the metric but may show less useful group help. Conversely, unused group names increase maintenance noise but are less risky. Because group names are string identifiers, case and underscore differences matter. The repeated generic descriptions are easy to update mechanically but can hide semantic mistakes in individual group assignments.

## Test/Build Signals

`jq` parses the file successfully as a JSON object with 138 keys. Useful validation is a cross-check that every group token referenced by `icl-metrics.json` either appears here or is intentionally handled as a built-in/default group. Perf metric listing tests can confirm descriptions are attached to representative groups across top-down, memory, frontend, core, power, and issue categories.
