# Research: sources/linux/drivers/usb/dwc3/trace.h

## Purpose
This header declares the DWC3 ftrace event set. It provides structured logging for port capability changes, register I/O, raw hardware events, control requests, gadget requests, generic and endpoint commands, TRB preparation/completion, and endpoint enable/disable state.

## Important APIs/Data Structures
- `TRACE_SYSTEM dwc3` names the trace subsystem.
- Event classes include `dwc3_log_set_prtcap`, `dwc3_log_io`, `dwc3_log_event`, `dwc3_log_ctrl`, `dwc3_log_request`, `dwc3_log_generic_cmd`, `dwc3_log_gadget_ep_cmd`, `dwc3_log_trb`, and `dwc3_log_ep`.
- Concrete events include `dwc3_set_prtcap`, `dwc3_readl`, `dwc3_writel`, `dwc3_event`, `dwc3_ctrl_req`, request allocation/free/queue/dequeue/giveback events, gadget command events, TRB events, and endpoint enable/disable events.
- Formatting relies on decode helpers from `debug.h` and DWC3 state such as endpoint names, request fields, TRB fields, and xHCI base address.

## Control Flow
Call sites invoke `trace_dwc3_*()` functions generated from this header. The trace subsystem captures fields in `TP_fast_assign` and prints decoded human-readable messages through `TP_printk`. The bottom of the file sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` before including `<trace/define_trace.h>`.

## Dependencies
The header depends on Linux tracepoint APIs, byte-order helpers, USB endpoint types, DWC3 `core.h`, and DWC3 `debug.h` decode helpers. It assumes the traced DWC3, endpoint, request, and TRB objects are valid for field extraction when the tracepoint is called.

## Integration Points
- `io.h` uses the register I/O tracepoints.
- `gadget.c` uses request, command, event, endpoint, and TRB tracepoints.
- Core mode-setting code can use `trace_dwc3_set_prtcap()`.
- Trace output is consumed through standard kernel tracing interfaces.

## Risks
- Tracepoints are often called in IRQ or locked paths; field extraction and formatting must avoid side effects and invalid memory access.
- Adding fields can expose uninitialized state if call sites trace partially constructed objects.
- Event formatting depends on debug decode helpers, so changes in DWC3 constants must stay aligned with decode strings.

## Test/Build Signals
- Build validates trace event syntax, generated prototypes, and call-site signature compatibility.
- Runtime validation includes enabling DWC3 trace events under tracefs during gadget enumeration, transfers, endpoint commands, and register I/O.
