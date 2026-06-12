# Research: sources/linux/tools/perf/util/trace-event.h

## Purpose
Defines trace_event, tracing_data, scripting_ops, scripting_context, and trace-event parsing/formatting APIs.

## Important APIs/Data Structures
- Primary symbols visible in this file: evlist, machine, perf_sample, perf_event, perf_tool, thread, tep_plugin_list, evsel, tep_format_field, trace_event, tep_handle, tep_event, tracing_data, addr_location, perf_session, perf_stat_config, scripting_ops, scripting_context.
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Record paths create tracing_data, read paths initialize trace_event and parse metadata, scripting paths register ops and update context per sample.

## Dependencies
- Direct includes observed in the file: <stdbool.h>, <stdio.h>, <sys/types.h>, <linux/types.h>, <event-parse.h>, <linux/compiler.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Public contract between trace metadata recording, libtraceevent parsing, scripting engines, and perf tool event processing.

## Risks
Optional libtraceevent support changes inline field helpers; scripting_ops is a plugin ABI within perf.

## Test/Build Signals
- Compile both HAVE_LIBTRACEEVENT and fallback configurations and run tracepoint record/report/script coverage.
- Review build matrix coverage because this file contains preprocessor-gated paths.
