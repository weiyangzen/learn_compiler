# Research: sources/linux/tools/tracing/rtla/src/trace.c

## Purpose
`trace.c` wraps tracefs/libtraceevent operations used by RTLA tools. It creates and destroys trace instances, starts/stops tracing, saves trace output, enables extra events, manages event filters/triggers, and counts missed events.

## Important APIs/Data Structures
The main data types are `struct trace_instance` and `struct trace_events` from `trace.h`. Public APIs include `trace_instance_init/start/stop/destroy`, `enable_tracer_by_name()`, `save_trace_to_file()`, `trace_event_alloc()`, `trace_events_enable/disable/destroy()`, and `trace_set_buffer_size()`.

## Control Flow
Initialization allocates a `trace_seq`, creates a tracefs instance, loads local TEP events, turns tracing off, and registers a missed-event callback. Event strings are parsed into system and optional event names. Enabling an event writes the event enable, then optional filter and trigger. Disabling reverses filters/triggers, saves hist trigger output when applicable, and disables events. Destruction disables the tracer and frees tracefs/TEP/sequence state.

## Dependencies
The file depends on libtracefs, libtraceevent, POSIX file IO, `utils.h` allocation/logging helpers, and tracefs event file semantics.

## Integration Points
RTLA command modules rely on trace instances for private tracing sessions. Command-line `-e`, `--filter`, `--trigger`, trace buffer size, and trace saving flow through these functions.

## Risks
Filter and trigger APIs reject system-wide event groups because they require a single event name. Hist trigger output is saved to the current working directory with a generated filename. Missed-event count uses `UINT64_MAX` as "unknown number", so reporting code must distinguish saturation from an exact count.

## Test/Build Signals
Build requires tracefs and traceevent headers/libs. Runtime tests need writable tracefs and kernel support for selected events/triggers. Trace export paths are indirectly exercised by RTLA shell tests using `--trace` and event options.
