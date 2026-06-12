# Research: sources/linux/kernel/trace/bpf_trace.h

## Purpose

`bpf_trace.h` defines the trace event used by BPF trace printk helpers. It is included with `CREATE_TRACE_POINTS` by `bpf_trace.c`, so it generates the `bpf_trace:bpf_trace_printk` event that receives formatted strings from `bpf_trace_printk()` and `bpf_trace_vprintk()`.

## Important APIs/Data Structures

- `TRACE_SYSTEM bpf_trace` names the tracepoint system.
- `TRACE_EVENT(bpf_trace_printk, ...)` declares one event with:
  - `TP_PROTO(const char *bpf_string)`
  - `TP_ARGS(bpf_string)`
  - `TP_STRUCT__entry(__string(bpf_string, bpf_string))`
  - `TP_fast_assign(__assign_str(bpf_string))`
  - `TP_printk("%s", __get_str(bpf_string))`
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE bpf_trace` allow the tracepoint definition generator to find this local header.

## Control Flow

- `bpf_trace.c` defines `CREATE_TRACE_POINTS` and includes this header, causing tracepoint storage and helper functions to be generated.
- BPF printk helpers format data into a kernel buffer and call `trace_bpf_trace_printk(data.buf)`.
- The tracepoint copies the string into trace entry storage through the trace event string helpers and prints it with the event's `TP_printk` format.

## Dependencies

- Depends on `<linux/tracepoint.h>` and the kernel trace event macro system.
- The generated event is consumed by code in `bpf_trace.c` and by tracing user interfaces that enable or read `bpf_trace/bpf_trace_printk`.
- The include guard supports multi-read semantics required by trace event headers.

## Integration Points

- `bpf_get_trace_printk_proto()` and `bpf_get_trace_vprintk_proto()` in `bpf_trace.c` schedule work to enable this event via `trace_set_clr_event("bpf_trace", "bpf_trace_printk", 1)`.
- User space sees the event under the `bpf_trace` trace system and `bpf_trace_printk` event name.
- The generated `trace_bpf_trace_printk()` call site is the direct bridge from BPF helper output to the tracing ring buffer.

## Risks

- The event stores a dynamic string; callers must pass a valid NUL-terminated formatted buffer.
- Changing `TRACE_SYSTEM`, event name, field name, or include metadata would break helper call sites or user-space expectations.
- The event is intentionally simple, so semantic changes should be made in `bpf_trace.c` helper code rather than by adding side effects here.

## Test/Build Signals

- Build signals are trace event generation errors, duplicate tracepoint definitions, or missing generated `trace_bpf_trace_printk()` references.
- Runtime validation is a BPF program that calls `bpf_trace_printk()` or `bpf_trace_vprintk()` and confirms records appear in the `bpf_trace/bpf_trace_printk` event.
- Because this is a trace event header, include-path and `CREATE_TRACE_POINTS` usage are important build checks.
