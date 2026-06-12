# Research: sources/linux/drivers/usb/gadget/udc/trace.h

## Purpose
This header declares tracepoints for the USB gadget UDC framework under `TRACE_SYSTEM gadget`. It provides structured tracing for gadget-level operations, endpoint operations, and USB request operations so runtime state and return codes can be observed through the kernel tracing infrastructure.

## Important APIs and Data Structures
The header defines three event classes with `DECLARE_EVENT_CLASS()`: `udc_log_gadget`, `udc_log_ep`, and `udc_log_req`. It then instantiates events with `DEFINE_EVENT()`.

Gadget events include `usb_gadget_set_state`, `usb_gadget_frame_number`, `usb_gadget_wakeup`, `usb_gadget_set_remote_wakeup`, `usb_gadget_set_selfpowered`, `usb_gadget_clear_selfpowered`, `usb_gadget_vbus_connect`, `usb_gadget_vbus_draw`, `usb_gadget_vbus_disconnect`, `usb_gadget_connect`, `usb_gadget_disconnect`, `usb_gadget_deactivate`, and `usb_gadget_activate`. Endpoint events include `usb_ep_set_maxpacket_limit`, `usb_ep_enable`, `usb_ep_disable`, `usb_ep_set_halt`, `usb_ep_clear_halt`, `usb_ep_set_wedge`, `usb_ep_fifo_status`, and `usb_ep_fifo_flush`. Request events include `usb_ep_alloc_request`, `usb_ep_free_request`, `usb_ep_queue`, `usb_ep_dequeue`, and `usb_gadget_giveback_request`.

The trace payloads capture `struct usb_gadget`, `struct usb_ep`, and `struct usb_request` fields such as speed, state, power draw, gadget quirks, endpoint name and packet limits, endpoint direction/address, request length/actual bytes, scatter-gather counts, stream ID, flags, status, return code, and request pointer.

## Control Flow
The header uses the standard tracepoint include guard pattern with `TRACE_HEADER_MULTI_READ`. Each event class defines prototype arguments, trace entry fields, fast assignment from runtime objects, and a formatted print string. After declarations, it sets `TRACE_INCLUDE_PATH` to `.` and `TRACE_INCLUDE_FILE` to `trace`, then includes `<trace/define_trace.h>` so a C file defining `CREATE_TRACE_POINTS` can instantiate the tracepoints.

## Dependencies
The header depends on Linux types, tracepoint macros, endian helpers, and USB gadget structures through `<linux/usb/gadget.h>`. It depends on the trace build system honoring `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE`, and on exactly one compilation unit, `trace.c`, defining `CREATE_TRACE_POINTS`.

## Integration Points
The declared tracepoints are intended for USB gadget framework and UDC code paths that report gadget state changes, endpoint operations, and request lifecycle events. `trace.c` is the local integration point that materializes the declarations. Userspace tracing tools can consume the generated `gadget` trace events when enabled.

## Risks
Trace payloads directly read fields from pointers passed to the tracepoint, so callers must pass valid `struct usb_gadget`, `struct usb_ep`, and `struct usb_request` objects for the duration of trace evaluation. The print formats compress many boolean gadget flags into colon-separated text, which is compact but can be ambiguous when fields are absent. Event ABI shape matters for tracing users; field renames or format changes can affect scripts that parse these events.

## Test/Build Signals
Build signals include successful trace header expansion through `trace.c` with no duplicate event definitions and valid field references against current USB gadget structures. Runtime signals include visible `gadget:*` trace events for gadget state transitions, endpoint enable/disable/halt activity, request queue/dequeue, and giveback operations when tracing is enabled.
