# Research: sources/linux/tools/perf/util/trace-event-info.c

## Purpose
Records tracing metadata needed to decode tracepoint samples into perf.data or a temporary tracing-data payload.

## Important APIs/Data Structures
- Primary symbols visible in this file: tracepoint_path, stat, dirent, evsel, tracing_data, record_file(), record_header_files(), name_in_tp_list(), copy_event_system(), record_ftrace_files(), system_in_tp_list(), record_event_files(), record_proc_kallsyms(), write(), record_ftrace_printk(), record_saved_cmdline(), put_tracepoints_path(), get_tracepoints_path().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
It resolves selected tracepoint paths, writes a tracing-data header, records header files, ftrace/event format files, empty kallsyms compatibility data, printk formats, and saved cmdlines.

## Dependencies
- Direct includes observed in the file: <dirent.h>, <mntent.h>, <stdio.h>, <stdlib.h>, <string.h>, <stdarg.h>, <sys/types.h>, <sys/stat.h>, <sys/wait.h>, <fcntl.h>, <unistd.h>, <errno.h>, <stdbool.h>, <linux/list.h>, <linux/kernel.h>, <linux/zalloc.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Works with evsel lists, tracingfs helpers, tracepoint discovery, libtraceevent consumers, and perf.data synthetic tracing records.

## Risks
Global output_fd, tracingfs races, endian-sensitive size patching, temp-file handling, and tracepoint name/id resolution are sensitive failure points.

## Test/Build Signals
- Record perf.data with tracepoints selected by name and ID, with temporary and direct output, then decode on same and opposite endian/word-size assumptions when possible.
