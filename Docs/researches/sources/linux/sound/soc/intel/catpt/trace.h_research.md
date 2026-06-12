# Research: sources/linux/sound/soc/intel/catpt/trace.h

## Purpose
`trace.h` defines ftrace tracepoints for CATPT IRQ and IPC activity. It records IPC headers for requests, replies, notifications, IRQ status, and optional payload hex dumps.

## Important APIs/Data Structures
It declares event class `catpt_ipc_msg` and derives `catpt_irq`, `catpt_ipc_request`, `catpt_ipc_reply`, and `catpt_ipc_notify`. `TRACE_EVENT_CONDITION(catpt_ipc_payload)` captures dynamic payload bytes only when both data and size are nonzero.

## Control Flow
The header is included normally by IPC users, while `device.c` defines `CREATE_TRACE_POINTS` before including it to instantiate the tracepoints. Runtime trace calls are placed around mailbox send, receive, notification, and IRQ status paths.

## Dependencies
It depends on Linux tracepoint infrastructure and basic integer types. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` are set so `trace/define_trace.h` can generate the implementation for this local header.

## Integration Points
`ipc.c` calls the IPC tracepoints, and `device.c` owns tracepoint definition. The payload tracepoint helps correlate packed structures from `messages.h` with firmware responses.

## Risks
Payload tracing copies arbitrary IPC payload lengths into a dynamic trace buffer, so it relies on callers passing bounded sizes from mailbox configuration or known structures. The include guard must allow `TRACE_HEADER_MULTI_READ` behavior required by tracepoint generation.

## Test/Build Signals
Build signals include successful tracepoint generation with `CREATE_TRACE_POINTS`. Runtime signals include visible `intel_catpt` events under ftrace and correct hex payload output when IPC traffic occurs.
