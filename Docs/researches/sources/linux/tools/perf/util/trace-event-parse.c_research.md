# Research: sources/linux/tools/perf/util/trace-event-parse.c

## Purpose
Provides helpers around libtraceevent parsing, common trace fields, task-state decoding, printk/saved-cmdline registration, and sample flag formatting support.

## Important APIs/Data Structures
- Primary symbols visible in this file: tep_handle, tep_event, tep_format_field, tep_record, trace_seq, tep_print_arg_field, tep_print_flag_sym, tep_print_arg, flag, get_common_field(), tep_read_number(), common_lock_depth(), common_flags(), common_pc(), raw_field_value(), read_size(), event_format__fprintf(), find_arg_field().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
It locates common fields lazily, reads raw numbers through tep, parses ftrace/event format buffers, registers printk strings and comms, and maps known textual flags to numeric values.

## Dependencies
- Direct includes observed in the file: <stdio.h>, <stdlib.h>, <string.h>, <errno.h>, "debug.h", "trace-event.h", <linux/ctype.h>, <linux/kernel.h>, <event-parse.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used after trace-event-read loads tracing metadata and by scripting/reporting code that needs formatted tracepoint payloads.

## Risks
Static cached offsets must match the active tep handle/event layout; malformed format text or missing fields can return zeros that look valid.

## Test/Build Signals
- Decode sched and ftrace events, validate common flags/preempt/lock-depth fields, saved command names, printk strings, and known flag symbols.
