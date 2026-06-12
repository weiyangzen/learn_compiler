# Research: sources/linux/tools/perf/util/trace-event-read.c

## Purpose
Reads serialized tracing metadata from perf.data and initializes a trace_event/libtraceevent context.

## Important APIs/Data Structures
- Primary symbols visible in this file: tep_handle, __do_read(), do_read(), skip(), read4(), tep_read_number(), read8(), read_proc_kallsyms(), read_ftrace_printk(), read_header_files(), read_ftrace_file(), read_event_file(), read_ftrace_files(), read_event_files(), read_saved_cmdline(), trace_report().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
It validates the tracing magic/tag, reads version/endian/long/page-size data, parses header files, ftrace files, event files, kallsyms compatibility payload, printk formats, and saved cmdlines.

## Dependencies
- Direct includes observed in the file: <dirent.h>, <stdio.h>, <stdlib.h>, <string.h>, <stdarg.h>, <sys/types.h>, <sys/stat.h>, <sys/wait.h>, <sys/mman.h>, <event-parse.h>, <fcntl.h>, <unistd.h>, <errno.h>, "trace-event.h", "debug.h", "util.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Consumes the format emitted by trace-event-info.c and feeds trace_event__init plus parse helpers from trace-event-parse.c.

## Risks
Short reads, repipe write failures, old version handling, unbounded allocation sizes, and endian conversion errors can break decoding.

## Test/Build Signals
- Round-trip tracepoint perf.data, test repipe mode, read old pre-0.6 data without saved_cmdlines, and fuzz truncated tracing metadata.
