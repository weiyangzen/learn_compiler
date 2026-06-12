# Research: sources/linux/tools/perf/util/topdown.h

## Purpose
Declares topdown parsing support for hardware metric grouping.

## Important APIs/Data Structures
- Primary symbols visible in this file: evsel, arch_topdown_sample_read().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers pass an evlist and an optional error string pointer to arch_evlist__cmp for event-list comparison/validation.

## Dependencies
- Direct includes observed in the file: <stdbool.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Connects architecture-specific topdown logic with generic evlist handling.

## Risks
The header is a thin contract; architecture implementations must provide the function when the build enables the feature.

## Test/Build Signals
- Compile topdown users on supported and unsupported architectures and run metric grouping validation paths.
- Review build matrix coverage because this file contains preprocessor-gated paths.
