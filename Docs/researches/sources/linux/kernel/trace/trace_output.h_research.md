# Research: sources/linux/kernel/trace/trace_output.h

## Purpose

This header declares trace output formatting and event-registry helpers shared by tracing implementation files. It is the local interface to the functions implemented primarily in `trace_output.c`.

## Important APIs and Data Structures

- Message-only printk output helpers: `trace_print_bputs_msg_only()`, `trace_print_bprintk_msg_only()`, and `trace_print_printk_msg_only()`.
- Symbol formatting helpers: `seq_print_ip_sym()`, `seq_print_ip_sym_offset()`, `seq_print_ip_sym_no_offset()`, and `trace_seq_print_sym()`.
- Context and latency printers: `trace_print_context()`, `trace_print_lat_context()`, and `trace_print_lat_fmt()`.
- Event field and registry APIs: `print_event_fields()`, `trace_event_read_lock()`, `trace_event_read_unlock()`, `ftrace_find_event()`, `register_trace_event()`, and `__unregister_trace_event()`.
- `trace_nop_print()` provides fallback output for unknown/simple event types.
- `trace_event_sem` is exported for callers that must hold the read/write semaphore.
- `SEQ_PUT_FIELD` and `SEQ_PUT_HEX_FIELD` provide binary/hex sequence output macros.
- `print_function_args()` is declared when function-argument tracing is enabled and falls back to printing `()` otherwise.

## Control Flow

The header has no standalone runtime control flow. It routes callers to the correct output helper declarations and supplies inline wrappers that add or remove `TRACE_ITER(SYM_OFFSET)` before calling `seq_print_ip_sym()`.

## Dependencies

It depends on `linux/trace_seq.h` and local trace core definitions in `trace.h`. Its function-argument interface is gated by `CONFIG_FUNCTION_TRACE_ARGS`.

## Integration Points

Files such as `trace_kdb.c`, `trace_mmiotrace.c`, dynamic event code, and trace core readers include this header to format trace entries and access event registration. The macros are used by binary/hex printers in `trace_output.c`.

## Risks

- Prototype drift between this header and `trace_output.c` would break callers across the trace subsystem.
- Callers using `ftrace_find_event()` must respect the documented read-lock requirement, or event lookup can race unregister.
- The fallback `print_function_args()` hides argument details when `CONFIG_FUNCTION_TRACE_ARGS` is disabled, which is expected but affects output completeness.

## Test and Build Signals

Build signals are successful compilation of trace output users across configurations with and without function-argument tracing. Runtime signals are indirect: symbol formatting, event lookup, field dumping, and fallback `()` argument printing behave as expected.
