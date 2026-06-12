# Research: sources/linux/tools/perf/util/counts.h

## Purpose
Declares the count-storage container and inline accessors for perf event count values.

## Important APIs/data structures
Defines `struct perf_counts` with `scaled`, `values`, and `loaded` xyarrays. Provides inline `perf_counts`, `perf_counts__is_loaded`, and `perf_counts__set_loaded` helpers plus lifecycle declarations.

## Control flow
Inline accessors index directly into xyarrays by CPU-map index and thread index. Lifecycle logic is implemented in `counts.c`.

## Dependencies
Includes Linux types, `xyarray`, libperf evsel value types, and bool.

## Integration points
Used by stat/counting code to read and mark values associated with an evsel.

## Risks
No bounds checks are performed by the inline wrappers beyond whatever `xyarray__entry` provides. Callers must use matching dimensions from allocation.

## Test/build signals
Compile with evsel/stat users and test loaded flag transitions through the inline helpers.
