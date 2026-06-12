# Research: sources/linux/drivers/usb/gadget/udc/cdns2/cdns2-trace.h

## Purpose
`cdns2-trace.h` declares the Linux ftrace events for the Cadence USBHS-DEV gadget driver. It provides structured observability for pullup state, endpoint halt/configuration, USB and DMA interrupts, EP0 setup/control requests, request lifecycle, TRB queue/complete operations, raw ring dumps, and driver/device state messages.

## Important APIs and Data Structures
The header sets `TRACE_SYSTEM` to `cdns2-dev` and `TRACE_SYSTEM_VAR` to `cdns2_dev`. It declares reusable event classes including `cdns2_log_enable_disable`, `cdns2_log_simple`, `cdns2_log_doorbell`, `cdns2_log_usb_irq`, `cdns2_log_epx_irq`, `cdns2_log_ep0_irq`, `cdns2_log_ctrl`, `cdns2_log_request`, `cdns2_log_trb`, `cdns2_log_ring`, `cdns2_log_ep`, `cdns2_log_request_handled`, and `cdns2_log_epx_reg_config`.

Concrete events include `cdns2_pullup`, `cdns2_no_room_on_ring`, `cdns2_ep0_status_stage`, `cdns2_ep0_setup`, `cdns2_device_state`, `cdns2_ep_halt`, `cdns2_wa1`, `cdns2_doorbell_ep0`, `cdns2_doorbell_epx`, `cdns2_usb_irq`, `cdns2_dma_ep_ists`, `cdns2_epx_irq`, `cdns2_ep0_irq`, `cdns2_ctrl_req`, request enqueue/error/alloc/free/dequeue/giveback events, TRB queue/complete events, `cdns2_ring`, endpoint enable/disable/busy-halt events, `cdns2_request_handled`, and `cdns2_epx_hw_cfg`.

The events directly inspect `struct cdns2_device`, `struct cdns2_endpoint`, `struct cdns2_request`, `struct cdns2_trb`, and `struct usb_ctrlrequest`. They also use decoder helpers from `cdns2-debug.h`, such as USB IRQ, EP IRQ, control request, TRB, and raw ring decoders.

## Control Flow
This header defines instrumentation hooks rather than controller behavior. When a CDNS2 runtime path invokes a generated `trace_cdns2_*()` helper, the tracepoint copies stable fields into its entry, optionally reads current hardware registers, and formats the event with decoder helpers. Request events snapshot USB request fields and TRB span. Ring events copy the transfer ring and endpoint state into dynamic trace arrays before decoding, so post-event ring mutation does not affect the printed snapshot.

## Dependencies
The header depends on Linux tracing macros, Linux types, byte-order helpers, USB chapter 9 definitions, `cdns2-gadget.h`, and `cdns2-debug.h`. It reads MMIO registers with `readl()`/`readw()`/`readb()` through register pointers stored in `struct cdns2_device`, so it is coupled to the CDNS2 register map and endpoint selection conventions.

## Integration Points
Trace events integrate with the kernel tracing filesystem and with CDNS2 implementation call sites. They are also a debugging interface for gadget enumeration, endpoint programming, DMA doorbells, ring occupancy, request completion, and WA1 workaround behavior. The `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and final `<trace/define_trace.h>` include are required for trace generation when `cdns2-trace.c` defines `CREATE_TRACE_POINTS`.

## Risks
Tracepoints can introduce build breakage if private struct fields or decoder helper signatures change. Events that read MMIO registers assume the device is live and the selected endpoint/register state is meaningful. The ring trace event copies `TR_SEG_SIZE` bytes and allocates a large dynamic buffer sized from `TRBS_PER_SEGMENT`, so enabling it may be expensive. String arguments such as simple messages are copied into trace entries, but callers must still pass valid pointers at trace invocation time.

## Test and Build Signals
Build signals include successful macro expansion, no duplicate trace symbols, and no format/type warnings from tracepoint definitions. Runtime signals include visible `cdns2-dev` events, decodable USB IRQ and TRB output, request lifecycle traces matching queue/dequeue/giveback behavior, and ring dumps that align with observed ADMA endpoint statuses during enumeration and data transfer tests.
