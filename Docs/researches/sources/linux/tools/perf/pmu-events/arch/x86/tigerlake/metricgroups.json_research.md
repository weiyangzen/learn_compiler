# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/metricgroups.json

## Purpose

This JSON file defines Tiger Lake metric-group descriptions for perf. It is not an event table; it maps group names to human-readable explanations so perf can classify and describe higher-level metrics.

## Important APIs and Data Structures

The file is a JSON object with 138 string entries. Keys are metric group names such as `Backend`, `Frontend`, `MemoryBound`, `TopdownL1`, `TopdownL6`, `tma_backend_bound_group`, `tma_fetch_latency_group`, and `tma_issueLat`. Values are short descriptions, commonly either "Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet", "Metrics for top-down breakdown at level N", "Metrics contributing to ... category", or "Metrics related by the issue ...".

## Control Flow

Perf consumes this file as metadata associated with metrics, not as hardware event encodings. When a metric references a group key, the corresponding string supplies grouping context for listing, help text, and top-down organization. No counters are programmed directly from this file.

## Dependencies

The keys depend on names used by Tiger Lake metric definitions in adjacent metric files. The descriptions depend on the top-down microarchitecture analysis taxonomy and must remain synchronized with metric group names used elsewhere. Because this file is a string map, parsers must not treat it like the event arrays in the same directory.

## Integration Points

The groups provide classification for cache, memory, frontend, backend, retiring, bad speculation, FLOPS, power, OS, SMT, and issue-oriented metrics. They integrate with event files indirectly by organizing derived metrics that consume the hardware events from cache, memory, frontend, floating-point, pipeline, and other Tiger Lake tables.

## Risks

The main risk is key drift: if a metric references a group not present here, perf may lose descriptive grouping. Conversely, stale groups may remain unused but still appear valid. Parser assumptions are another risk because this file's top-level object differs from the top-level arrays used by the event files.

## Test/Build Signals

Build validation should parse the file as an object with string values and preserve all group names. Runtime signals include `perf list --metrics` or equivalent metric listing showing readable group descriptions for top-down and TMA groups without JSON parser errors.
