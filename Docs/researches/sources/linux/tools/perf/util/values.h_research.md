# Research: sources/linux/tools/perf/util/values.h

## Purpose
Defines perf_read_values and its initialization, update, display, and destroy API.

## Important APIs/Data Structures
- Primary symbols visible in this file: evsel, perf_read_values, perf_read_values_init(), perf_read_values_destroy(), perf_read_values_add_value(), perf_read_values_display().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers create a values table, add counter values keyed by pid/tid/evsel, print it, and destroy it.

## Dependencies
- Direct includes observed in the file: <stdio.h>, <linux/types.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Depends on evsel names/indices for display while keeping the structure independent of the full evsel definition.

## Risks
The structure stores borrowed evsel pointers, so evsels must outlive display.

## Test/Build Signals
- Compile read-value users and run lifetime tests where evsels remain valid through display.
- Review build matrix coverage because this file contains preprocessor-gated paths.
