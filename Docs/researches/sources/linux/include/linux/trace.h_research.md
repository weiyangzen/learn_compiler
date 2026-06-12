# Research: sources/linux/include/linux/trace.h

## Purpose
This header declares high-level tracing export and trace-array helper interfaces used by ftrace/tracing clients.

## Important APIs/data structures
- `struct trace_export` describes an external trace sink with an RCU-linked list node, a write callback, flags, and private data.
- Export flags identify function, event, and marker streams.
- APIs include `register_ftrace_export()`, `unregister_ftrace_export()`, `trace_printk_init_buffers()`, `trace_array_printk()`, `trace_array_init_printk()`, `trace_array_get_by_name()`, `trace_array_put()`, and `trace_array_destroy()`.
- The `trace_array_puts()` macro records a string with the caller instruction pointer.

## Control flow
With `CONFIG_TRACING`, clients register exporters or obtain a named trace array, initialize printk support, emit strings/formatted records, and release or destroy arrays. Without tracing, inline stubs either do nothing, return `-ENODEV`, or return `NULL`.

## Dependencies
The header uses tracing Kconfig state, bit macros, RCU annotation conventions, and `struct trace_array` definitions supplied by tracing internals.

## Integration points
It connects ftrace exporters, trace instances, printk-style trace output, and osnoise architecture hooks.

## Risks
Callers must handle disabled-tracing stubs. Export write callbacks run in tracing contexts where sleeping or recursion can be unsafe. Trace-array lifetime must be paired with `trace_array_put()` or destruction.

## Test/build signals
Build signals include both `CONFIG_TRACING=y` and disabled tracing. Runtime signals include successful exporter registration/unregistration, trace instance lookup, printk buffer initialization, and no-op behavior in stub builds.
