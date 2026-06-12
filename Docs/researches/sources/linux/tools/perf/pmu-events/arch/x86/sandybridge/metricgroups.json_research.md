# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/metricgroups.json

## Purpose

This file defines human-readable descriptions for Sandy Bridge metric group names. It is a JSON object with 117 group-name keys mapped to description strings. Most descriptions identify groups derived from the Top-down Microarchitecture Analysis spreadsheet, while top-down level groups and generated `tma_*_group` entries describe metric hierarchy categories.

## Important APIs and Data Structures

Unlike the event files, this file is not an array of event objects. Its data structure is a dictionary from group identifier to description. Keys include broad groups such as `Backend`, `Frontend`, `MemoryBound`, `Power`, `Pipeline`, and `Summary`; top-down level groups such as `TopdownL1` through `TopdownL6`; generated names such as `tma_L1_group`; and issue/category groups such as `tma_issueTLB`, `tma_fetch_latency_group`, and `tma_ports_utilization_group`.

The group names are intended to match semicolon-separated tokens in `MetricGroup` fields in `snb-metrics.json`.

## Control Flow

There is no executable control flow. The declarative lookup flow is: metrics provide `MetricGroup` tokens, this file provides display/explanation text for those tokens, and perf or documentation tooling can show grouped metric lists with descriptions.

## Dependencies

The file depends primarily on `snb-metrics.json`, because its keys are useful only if metrics reference them. It does not depend on raw event selector fields. It also indirectly depends on the architecture-specific metric vocabulary staying consistent across Sandy Bridge metric records.

## Integration Points

This file is the grouping metadata layer for derived metrics. It integrates with all event files only indirectly through `snb-metrics.json`: raw events provide counters, metrics combine them, and metric groups organize the resulting metrics for users.

## Risks

The main risk is mismatch between group keys here and `MetricGroup` tokens in `snb-metrics.json`. A mismatch would not necessarily break raw event counting, but it would degrade metric discovery, grouping, or generated documentation. Another risk is assuming this file is an array like the event files; validation tools must handle its object shape separately.

## Test and Build Signals

The file should parse as a JSON object, not an array. Useful checks are that every semicolon-separated `MetricGroup` token in `snb-metrics.json` either has a description here or is intentionally handled elsewhere, and that all group descriptions are non-empty strings.
