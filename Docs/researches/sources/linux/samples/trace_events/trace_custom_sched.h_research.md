# Research: sources/linux/samples/trace_events/trace_custom_sched.h

## Purpose
Define custom trace event payloads for existing scheduler tracepoints.

## Important APIs/Data Structures
Uses `TRACE_CUSTOM_EVENT` for `sched_switch` and `sched_waking`, with custom fields for priorities and pids. Includes `define_custom_trace.h` with `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace_custom_sched`.

## Control Flow
The header is multi-read by the trace generation system. For each source tracepoint, it declares a custom record layout, assignment block, and print format using the original tracepoint arguments.

## Dependencies
Depends on `<linux/trace_events.h>` and prior inclusion of the base scheduler trace event header in the C file.

## Integration Points
Consumed by `trace_custom_sched.c` to generate custom sched event update helpers.

## Risks
Any signature drift in `sched_switch` or `sched_waking` breaks the custom event declarations.

## Test/Build Signals
Successful build and custom scheduler trace event format files are the validation signals.
