# Research: sources/linux/tools/verification/rv/include/trace.h

## Purpose

`trace.h` declares RV trace-instance helpers built on libtracefs/libtraceevent.

## Important APIs/Data Structures

`struct trace_instance`, `trace_instance_init()`, `trace_instance_start()`, `trace_instance_destroy()`, and `collect_registered_events()` are the main APIs.

## Control Flow

Callers initialize a trace instance, enable specific events, start tracing, iterate raw events through `collect_registered_events()`, and destroy resources.

## Dependencies

It depends on `<tracefs.h>` for tracefs and tep types.

## Integration Points

`in_kernel.c` uses this API to collect monitor event/error tracepoints while monitors run.

## Risks

The struct owns multiple resources that must be destroyed together. Event handlers must be registered in the tep handle before collection.

## Test/Build Signals

Successful trace-enabled `rv mon -t` sessions and clean teardown validate it.
