# Research: sources/linux/tools/perf/util/trace-event.c

## Purpose
Owns trace_event context initialization, resolver registration, cleanup, and tracepoint format lookup by event or ID.

## Important APIs/Data Structures
- Primary symbols visible in this file: tep_handle, tep_event, trace_event__init(), trace_event__init2(), trace_event__register_resolver(), tep_set_function_resolver(), trace_event__cleanup(), tp_format(), ERR_PTR(), trace_event__tp_format(), tep_find_event().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Initialization allocates a tep handle and plugins, setup registers resolver callbacks, cleanup unloads plugins and frees tep, and lookup queries tep events by name or ID.

## Dependencies
- Direct includes observed in the file: <stdio.h>, <unistd.h>, <stdlib.h>, <errno.h>, <sys/types.h>, <sys/stat.h>, <fcntl.h>, <linux/kernel.h>, <linux/err.h>, <event-parse.h>, <api/fs/tracing_path.h>, <api/fs/fs.h>, "trace-event.h", "machine.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Central context object for trace-event-read, trace-event-parse, perf script/report, and machine symbol resolution.

## Risks
Plugin and tep lifetimes must be paired; resolver registration depends on machine lifetime and valid symbol resolution callbacks.

## Test/Build Signals
- Decode tracepoint data with plugins enabled, resolve symbols in trace formats, and verify cleanup under failed initialization.
