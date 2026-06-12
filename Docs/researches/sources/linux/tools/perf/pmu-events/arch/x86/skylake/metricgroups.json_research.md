# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/metricgroups.json

## Purpose

This file defines human-readable descriptions for Skylake perf metric group names. Unlike the event JSON files, it is a JSON object whose keys are metric group identifiers and whose values explain the group origin or purpose.

## Important APIs/data structures

The top-level data structure is a mapping of 137 group names to description strings. It includes legacy or spreadsheet-derived group names such as `Backend`, `BadSpec`, `Branches`, `CacheHits`, `Frontend`, `MemoryBound`, `Pipeline`, and `Summary`, plus top-down group names such as `TopdownL1` through `TopdownL6` and `tma_*_group` categories.

Values are descriptions rather than event encodings. Many entries share the phrase that the grouping comes from a Top-down Microarchitecture Analysis Metrics spreadsheet, while later entries describe specific top-down levels or categories.

## Control flow

There is no control flow. Perf can use this mapping to annotate or display metric groups referenced elsewhere in the PMU events/metrics data. A selected metric group name resolves to a description for user-facing listing or documentation.

## Dependencies

The file depends on group names used by Skylake metric definitions elsewhere in the PMU events tree. It also depends on perf's expectation that `metricgroups.json` is an object mapping group-name strings to description strings, not an array of event records.

## Integration points

The integration point is perf's metric display and grouping layer. Event files in this work item provide aliases that metrics may reference; this file names the groups used to organize those metrics for `perf list`, top-down analysis, HPC views, memory analysis, branch analysis, and related categories.

## Risks

Because this file is object-shaped while neighboring files are array-shaped, generic tooling that assumes all JSON files contain arrays will fail. Group names are user-facing, so renaming keys can break metric grouping, documentation, scripts, or user muscle memory. Description strings are repeated heavily; broad edits risk accidental inconsistency without changing behavior.

## Test/build signals

Validation should confirm the file parses as a JSON object, all keys are unique by construction, and all values are strings. Perf build or generated PMU event tests should verify that metric group descriptions load without treating the file as event records. User-visible smoke testing can inspect `perf list` metric group output for representative `Topdown*`, `tma_*`, and legacy group names.
