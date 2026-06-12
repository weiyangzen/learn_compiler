# Research: sources/linux/tools/verification/rv/src/trace.c

## Purpose

`trace.c` provides tracefs/libtraceevent helpers for creating a tracing instance, collecting registered event callbacks, and destroying trace resources.

## Important APIs/Data Structures

`trace_instance_init()`, `trace_instance_start()`, `trace_instance_destroy()`, and `collect_registered_events()` are the exported functions.

## Control Flow

Initialization allocates a trace sequence, creates a tracefs instance, loads local event metadata, and leaves tracing off. Collection ignores events without handlers and stops when `should_stop()` is true. Destruction tears down tracefs instance, sequence, and tep handle.

## Dependencies

It depends on libtracefs, libtraceevent/tep, signal-aware RV stop state, and libc allocation.

## Integration Points

`in_kernel.c` uses these helpers for `rv mon -t` event/error tracing.

## Risks

Trace instance names must be valid for tracefs. Missing local event metadata or tracefs permissions abort setup. Callbacks are responsible for formatting safely.

## Test/Build Signals

Successful `rv mon -t` setup, printed events, and removed trace instances after exit validate this file.
