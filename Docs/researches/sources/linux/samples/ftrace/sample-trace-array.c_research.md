# Research: sources/linux/samples/ftrace/sample-trace-array.c

## Purpose

Sample module demonstrating kernel-side creation and use of an ftrace trace array instance plus a custom tracepoint event.

## Important APIs and Data Structures

Uses `trace_array_get_by_name()`, `trace_array_init_printk()`, `trace_array_printk()`, `trace_array_set_clr_event()`, `trace_array_put()`, `trace_array_destroy()`, a kthread, timer, work item, and `trace_sample_event()` from the companion header.

## Control Flow

Init creates or gets the `sample-instance` trace array and starts a kthread. The thread enables the custom event, starts a timer to disable it later via workqueue, then periodically sleeps, writes to the trace-array printk buffer, and emits the tracepoint. Exit stops the thread and destroys the trace array.

## Dependencies

Depends on ftrace instance support, trace events, timers, workqueues, kthreads, jiffies, and `sample-trace-array.h` with `CREATE_TRACE_POINTS` defined in this compilation unit.

## Integration Points

Built with `CONFIG_SAMPLE_TRACE_ARRAY`; integrates with tracefs by creating/using the `sample-instance` instance and `sample-subsystem:sample_event` event.

## Risks

Trace-array reference counting must stay balanced; event disable is deferred through work because timer context is limited; destroying an instance still in use would be unsafe.

## Test and Build Signals

Build signal includes successful tracepoint generation. Runtime signals are a tracefs instance named `sample-instance`, emitted printk/event records for several iterations, event disable after the timer, and clean unload.
