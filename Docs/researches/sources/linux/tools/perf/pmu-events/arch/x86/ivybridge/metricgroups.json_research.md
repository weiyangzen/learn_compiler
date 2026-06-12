# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/metricgroups.json

## Purpose
This JSON file defines the human-readable descriptions for 124 Ivy Bridge metric groups. Unlike the event and metric arrays, it is a single JSON object whose keys are group names and whose values describe the group.

## Important APIs/data structures
The data structure is a mapping from group name to description string. It includes high-level groups such as `Backend`, `Frontend`, `Power`, `SoC`, `Summary`, `MemoryBound`, `TopdownL1` through `TopdownL6`, and many `tma_*_group` categories that describe contributors to specific top-down metrics.

## Control flow
There is no procedural control flow. Perf's metric tooling uses this object as lookup metadata when presenting or organizing metric groups. Metrics in `ivb-metrics.json` refer to these names through semicolon-separated `MetricGroup` values; the lookup flow is from a metric's group token to this description mapping.

## Dependencies
The file depends on group names used by Ivy Bridge metrics. It also depends on perf tooling accepting an object-shaped metric-group JSON file rather than an array of event objects. Descriptions frequently reference the Top-down Microarchitecture Analysis Metrics spreadsheet, so the grouping taxonomy follows that model.

## Integration points
This file integrates directly with `ivb-metrics.json`. It improves `perf list --metrics` and metric discovery by explaining group tokens such as `tma_backend_bound_group`, `tma_issueTLB`, `FetchLat`, and `TopdownL2`. It does not define counters or formulas by itself.

## Risks
The primary risk is name drift between this file and `MetricGroup` fields in `ivb-metrics.json`; stale group keys make metrics harder to discover or explain. Because the file is object-shaped, scripts that assume every PMU JSON file is an array will fail. Descriptions are broad taxonomy labels, not measurement definitions, so they should not be used as a substitute for metric formulas.

## Test/build signals
Signals include successful JSON parsing as an object, successful association of metric group tokens with descriptions, and `perf list --metrics` showing useful group descriptions for Ivy Bridge metrics. A focused validation is to compare all group tokens used in `ivb-metrics.json` with keys in this file and identify intentional built-in groups versus missing descriptions.
