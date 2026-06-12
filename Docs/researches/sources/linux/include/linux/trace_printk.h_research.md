# Research: sources/linux/include/linux/trace_printk.h

## Purpose
This header provides printk-style helpers for writing diagnostic text into the tracing ring buffer and controlling trace capture state.

## Important APIs/data structures
- `enum ftrace_dump_mode` selects dump behavior for oops, all buffers, original CPU, or no dump.
- Public control helpers include `tracing_on()`, `tracing_off()`, `tracing_is_on()`, `tracing_snapshot()`, `tracing_snapshot_alloc()`, `tracing_start()`, and `tracing_stop()`.
- Output helpers include `trace_printk()`, `do_trace_printk()`, `trace_puts()`, `ftrace_vprintk()`, `trace_dump_stack()`, and `ftrace_dump()`.
- Format-checking macros place format strings in trace-printk sections and route constant strings to binary printk paths.

## Control flow
Callers invoke `trace_printk()` or `trace_puts()` from diagnostic code. With tracing enabled, the macros capture the caller instruction pointer and route strings to binary or normal trace output. With tracing disabled, stubs return success-like no-op values or do nothing.

## Dependencies
The header depends on compiler format attributes, instruction-pointer helpers, stringify support, and `CONFIG_TRACING`.

## Integration points
It integrates with ftrace ring buffers, snapshot support, debug stack dumps, and ad hoc kernel diagnostics that should avoid normal console printk paths.

## Risks
`trace_printk()` is not intended as permanent production instrumentation and can affect hot paths. Format strings and varargs must be valid. Calling from recursion-sensitive contexts can interact with tracing recursion guards.

## Test/build signals
Build signals include format checking and successful stub compilation without tracing. Runtime signals include visible trace output, functioning snapshots, valid ftrace dumps, and no warnings from trace-printk format sections.
