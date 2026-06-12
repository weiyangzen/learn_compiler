# Research: sources/linux/tools/perf/util/tracepoint.h

## Purpose
Declares tracepoint validation helpers and iteration macros for tracing event directories.

## Important APIs/Data Structures
- Primary symbols visible in this file: tp_event_has_id(), is_valid_tracepoint().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers use directory predicates or is_valid_tracepoint to filter candidate tracepoints.

## Dependencies
- Direct includes observed in the file: <dirent.h>, <string.h>, <stdbool.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Shared by trace-event-info and tracepoint parsing code that walks tracingfs.

## Risks
Macros assume directory naming and d_type behavior; filesystems that do not fill d_type may need stat fallback elsewhere.

## Test/Build Signals
- Compile users on filesystems with and without reliable dirent d_type and validate tracepoint filtering.
- Review build matrix coverage because this file contains preprocessor-gated paths.
