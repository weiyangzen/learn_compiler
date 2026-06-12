# Research: sources/linux/tools/perf/util/trace-event-scripting.c

## Purpose
Registers scripting backends, maintains the active scripting context, and formats branch/sample flags for scripts.

## Important APIs/Data Structures
- Primary symbols visible in this file: scripting_context, script_spec, list_head, scripting_ops, perf_event, perf_sample, evsel, addr_location, perf_session, LIST_HEAD(), script_spec__add(), script_spec_register(), script_spec__for_each(), scripting_context__update(), flush_script_unsupported(), stop_script_unsupported(), process_event_unsupported(), print_python_unsupported_msg().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Python/Perl specs are registered with real or unsupported ops depending on build flags, scripting_context__update snapshots event/sample/location state, and flag formatting maps PERF_IP_FLAG bits to names.

## Dependencies
- Direct includes observed in the file: <stdio.h>, <stdlib.h>, <string.h>, <errno.h>, <event-parse.h>, "debug.h", "event.h", "trace-event.h", "evsel.h", <linux/perf_event.h>, <linux/zalloc.h>, "util/sample.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by perf script and language-specific scripting backends, with optional libtraceevent/libpython/libperl support.

## Risks
Global scripting_context lifetime, duplicate spec registration, build-feature fallbacks, and string alignment in flag formatting can affect scripts.

## Test/Build Signals
- Build with and without Python, Perl, and libtraceevent; run perf script generation/execution and validate branch flag strings.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_LIBTRACEEVENT, HAVE_LIBPYTHON_SUPPORT, HAVE_LIBPERL_SUPPORT.
