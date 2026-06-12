# Research: sources/linux/drivers/usb/chipidea/trace.h

## Purpose
`trace.h` declares ChipIdea device-mode tracepoints for formatted log messages and transfer descriptor lifecycle events.

## Important APIs/Data Structures
It declares `ci_log(struct ci_hdrc *ci, const char *fmt, ...)`, a `TRACE_EVENT(ci_log)`, and an event class `ci_log_trb` used by `ci_prepare_td` and `ci_complete_td`. The TRB event captures endpoint name, `struct td_node`, `struct usb_request`, DMA address, remaining size, next pointer, token, endpoint type, total bytes, and TD status.

## Control Flow
The trace macros define field capture in `TP_fast_assign` and output formatting in `TP_printk`. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` allow `trace.c` to instantiate generated trace code through `trace/define_trace.h`.

## Dependencies
It includes Linux tracepoint/types headers, ChipIdea platform headers, `ci.h`, and `udc.h`. It uses UDC transfer descriptor masks such as `TD_TOTAL_BYTES` and `TD_STATUS`.

## Integration Points
UDC code can emit trace events around TD preparation and completion. `trace.c` creates the tracepoint definitions. The trace system name is `chipidea`.

## Risks
The tracepoint assumes endpoint descriptors and TD pointers are valid when tracing. Changes to UDC descriptor layouts or TD bit masks must be reflected here. Because this header participates in trace generation, include guard and `TRACE_HEADER_MULTI_READ` structure must remain intact.

## Test/Build Signals
Build with `CONFIG_USB_CHIPIDEA_UDC` should generate tracepoints without macro errors. Runtime trace validation can enable `chipidea:*` events and confirm TD events appear during gadget transfers.
