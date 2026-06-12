# Research: sources/linux/sound/soc/intel/avs/trace.h

## Purpose
`trace.h` declares the AVS tracepoint set for DSP core operations, IPC headers, IPC payload chunks, and D0ix decisions. It also provides convenience macros for tracing complete IPC request/reply/notification messages.

## Important APIs/data structures
- `TRACE_EVENT(avs_dsp_core_op)` logs core register state, mask, operation name, and requested flag.
- `DECLARE_EVENT_CLASS(avs_ipc_msg_hdr)` plus `DEFINE_EVENT()` create request, reply, and notification header tracepoints.
- `TRACE_EVENT_CONDITION(avs_ipc_msg_payload)` logs bounded chunks of message payload bytes with offset and total size.
- `TRACE_EVENT(avs_d0ix)` records D0ix operation decisions and associated IPC header.
- Helper macros `trace_avs_request()`, `trace_avs_reply()`, and `trace_avs_notify()` trace a header and call `trace_avs_msg_payload()`.

## Control flow
- The header expands to tracepoint declarations in normal includes and to definitions when included by `trace.c` with `CREATE_TRACE_POINTS`.
- The request/reply/notify macros expect an `avs_ipc_msg`-like object with `header`, `data`, and `size` fields.
- Payload tracing is conditional on non-null data and nonzero size.

## Dependencies
- Depends on `<linux/types.h>` and `<linux/tracepoint.h>`.
- Requires `trace_avs_msg_payload()` implementation from `trace.c`.
- Uses Linux trace include conventions with `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace`.

## Integration points
- Platform files use `trace_avs_dsp_core_op()` during power, power-gating, and stall operations.
- IPC transport code can use the message macros to inspect mailbox traffic without ad hoc debug logging.
- PM code can use `trace_avs_d0ix()` to explain ignored or accepted D0ix transitions.

## Risks
- Trace header path conventions are fragile; moving the file requires updating `TRACE_INCLUDE_PATH`.
- Macros evaluate the message pointer fields directly; callers must pass stable objects and valid payload pointers.
- Excessively large payloads rely on `trace.c` chunking to stay trace-buffer friendly.

## Test/build signals
- Build must include exactly one `CREATE_TRACE_POINTS` translation unit.
- `tracefs` should expose `intel_avs` events for core ops, IPC messages, payload chunks, and D0ix.
- Runtime IPC and PM traces should align with firmware command/response logs.
