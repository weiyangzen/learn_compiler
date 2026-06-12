# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/metricgroups.json

## Purpose

This file defines human-readable descriptions for Ivytown metric groups. Its 124 key/value entries map group names such as `TopdownL1`, `TopdownL4`, `MemoryBound`, `FetchLat`, `PortsUtil`, `Power`, and `tma_*_group` to descriptions used when perf displays or organizes metrics.

## Important APIs/Data Structures

The file is a JSON object, not an array. Keys are metric group identifiers and values are short descriptions. Most legacy group names point to the top-down microarchitecture analysis spreadsheet provenance, while `TopdownL1` through `TopdownL6`, `tma_L*_group`, and category-specific `tma_*_group` keys describe top-down breakdown levels or contributing categories.

## Control Flow

Perf reads this map as metadata for metric presentation. When metrics from `ivt-metrics.json` declare `MetricGroup` strings, those group names can be matched to descriptions from this file for listing, help, and user-facing grouping. There is no event programming path directly from this file.

## Dependencies

The map depends on the group names used by Ivytown metric descriptors. It also depends on perf's metric-group loader treating the file as an object of descriptions rather than an event or metric array. Consistency with `MetricGroup` semicolon-separated entries is the main contract.

## Integration Points

This file integrates with `perf list --metrics`, metric group help text, and any tooling that categorizes metrics by group. It provides the descriptive layer for metric groups used by top-down analysis, memory, frontend, backend, power, server, HPC, and issue-specific categories.

## Risks

Missing or misspelled group keys can leave metrics without useful descriptions. Because metric descriptors can include multiple semicolon-separated groups, descriptions must stay synchronized across legacy group names and generated `tma_*` names. Tooling that assumes this file is a JSON array will fail because it is a JSON object.

## Test/Build Signals

Signals include valid JSON object parsing, successful pmu-events generation, no missing-description warnings for common Ivytown metric groups, and `perf list --metrics` output that shows grouped Ivytown metrics with sensible descriptions.
