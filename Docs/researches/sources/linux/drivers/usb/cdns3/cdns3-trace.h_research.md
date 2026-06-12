# Research: sources/linux/drivers/usb/cdns3/cdns3-trace.h

## Purpose
This header defines the tracepoint surface for the older `cdns3` USBSS gadget driver. It is a Linux tracepoint provider header: it sets `TRACE_SYSTEM cdns3`, declares event classes and concrete events, and ends with `TRACE_INCLUDE_FILE cdns3-trace` plus `<trace/define_trace.h>` outside the include guard so a matching trace C file can instantiate the events.

## Important APIs/Data Structures
The public API is the generated `trace_cdns3_*()` call family. Events cover endpoint halt operations, WA1/WA2 workaround messages, doorbell writes, USB/endpoint/EP0 interrupts, control requests, request allocation/queue/dequeue/giveback, EP0 queueing, aligned-request buffers, TRB prepare/complete, ring dumps, endpoint enable/disable, and request-handled accounting. The trace payloads depend on `struct cdns3_device`, `struct cdns3_endpoint`, `struct cdns3_request`, `struct cdns3_trb`, and `struct usb_ctrlrequest`.

## Control Flow
There is no runtime control flow beyond tracepoint assignment and formatting. Each `TRACE_EVENT` or `DECLARE_EVENT_CLASS` captures fields in `TP_fast_assign()` and formats them in `TP_printk()`. Several event classes are reused through `DEFINE_EVENT` to keep payload layouts consistent across related operations.

## Dependencies
The header includes Linux tracepoint, byteorder, USB chapter 9 definitions, and local `core.h`, `cdns3-gadget.h`, and `cdns3-debug.h`. Decoding helpers such as `cdns3_decode_usb_irq()`, `cdns3_decode_epx_irq()`, `cdns3_decode_ep0_irq()`, `usb_decode_ctrl()`, and `cdns3_dbg_ring()` provide human-readable strings.

## Integration Points
The gadget and EP0 code calls the generated trace functions around hardware interrupts, request queueing, TRB programming, and endpoint state changes. Trace consumers can enable these events through ftrace/perf without changing driver behavior.

## Risks
Trace payloads dereference live endpoint/request/TRB state, so callers must pass initialized objects. Dynamic string buffers are bounded by `CDNS3_MSG_MAX`, but complex decoders may truncate. The header must remain consistent with the structures and flag names used by the cdns3 gadget implementation.

## Test/Build Signals
Successful kernel compilation with tracing enabled validates the trace macro syntax, included types, and event class instantiations. Runtime signals are trace output for request lifecycle, EP0 control traffic, doorbells, and interrupt decoding during gadget enumeration and transfer tests.
