# Research: sources/linux/tools/perf/util/tool.h

## Purpose
Defines perf_tool, callback typedefs, feature-header modes, and delegate_tool.

## Important APIs/Data Structures
- Primary symbols visible in this file: perf_session, perf_event, evlist, evsel, perf_sample, perf_tool, machine, ordered_events, show_feature_header, delegate_tool, int(), s64(), perf_tool__init(), perf_tool__compressed_is_stub(), process_event_sample_stub(), delegate_tool__init().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Command implementations embed or allocate perf_tool, override callbacks they handle, and pass the table into session processing.

## Dependencies
- Direct includes observed in the file: <stdbool.h>, <linux/types.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Shared by nearly every perf command that consumes perf.data or live events.

## Risks
Callback signature changes have wide blast radius; ordered-events and timestamp flags affect session ordering semantics.

## Test/Build Signals
- Compile all perf tools and run smoke tests for record/report/script/stat paths that override different callback subsets.
- Review build matrix coverage because this file contains preprocessor-gated paths.
