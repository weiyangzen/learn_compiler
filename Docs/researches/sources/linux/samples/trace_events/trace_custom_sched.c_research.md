# Research: sources/linux/samples/trace_events/trace_custom_sched.c

## Purpose
Attach custom trace events to existing scheduler tracepoints.

## Important APIs/Data Structures
Uses `for_each_kernel_tracepoint`, includes `<trace/events/sched.h>`, defines `CREATE_CUSTOM_TRACE_EVENTS`, and calls generated update helpers `trace_custom_event_sched_switch_update` and `trace_custom_event_sched_waking_update`.

## Control Flow
Module init iterates all kernel tracepoints and lets generated helpers attach custom event definitions to matching scheduler tracepoints. Exit has no explicit detach logic in this sample.

## Dependencies
Requires scheduler tracepoint definitions and custom trace event infrastructure.

## Integration Points
Integrates generated custom events from `trace_custom_sched.h` with existing `sched_switch` and `sched_waking` tracepoints.

## Risks
Relies on exact prototype compatibility with upstream scheduler tracepoints.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_TRACE_CUSTOM_EVENTS`; runtime event availability indicates successful attachment.
