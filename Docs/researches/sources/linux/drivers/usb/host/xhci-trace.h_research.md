# Research: sources/linux/drivers/usb/host/xhci-trace.h

## Purpose
This header declares the tracepoint system for the xHCI host controller driver. It defines event classes and concrete trace events for debug messages, contexts, TRBs, virtual devices, URBs, stream contexts, endpoint/slot/control contexts, rings, port status, doorbells, and debug-capability requests.

## Important APIs/Data Structures
- `TRACE_SYSTEM` is set to `xhci-hcd`, while `TRACE_SYSTEM_VAR` is set to `xhci_hcd` so generated C identifiers are valid.
- `DECLARE_EVENT_CLASS()` defines reusable layouts and printers such as `xhci_log_msg`, `xhci_log_ctx`, `xhci_log_trb`, `xhci_log_urb`, `xhci_log_ring`, `xhci_log_portsc`, and `xhci_dbc_log_request`.
- `DEFINE_EVENT()` creates concrete tracepoints, including `xhci_dbg_*`, `xhci_handle_*`, `xhci_queue_trb`, `xhci_urb_*`, `xhci_handle_cmd_*`, `xhci_ring_*`, `xhci_portsc_writel`, and `xhci_ring_*_doorbell`.
- Trace payloads reference xHCI and USB data structures: `struct xhci_hcd`, `struct xhci_container_ctx`, `struct xhci_ring`, `struct xhci_generic_trb`, `struct xhci_virt_device`, `struct urb`, `struct xhci_stream_info`, `struct xhci_ep_ctx`, `struct xhci_slot_ctx`, `struct xhci_input_control_ctx`, `struct xhci_port`, and `struct dbc_request`.
- Print helpers from xHCI debugging code decode hardware fields: `xhci_decode_trb()`, `xhci_decode_ep_context()`, `xhci_decode_slot_context()`, `xhci_decode_ctrl_ctx()`, `xhci_decode_portsc()`, `xhci_decode_doorbell()`, and `xhci_ring_type_string()`.

## Control Flow
Including this header normally provides tracepoint declarations guarded by `__XHCI_TRACE_H`. When included from `xhci-trace.c` with `CREATE_TRACE_POINTS`, the declarations are followed by a required out-of-guard block that sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE`, then includes `<trace/define_trace.h>` to generate tracepoint definitions.

Each event class captures a focused xHCI state snapshot in `TP_fast_assign()` and formats it in `TP_printk()`. For example, TRB events copy the four little-endian TRB fields before decoding them; URB events copy pipe, stream, status, endpoint direction/type, lengths, SG counts, and slot ID; ring events compute enqueue/dequeue DMA addresses; port events capture bus/port number plus PORTSC; doorbell events decode slot and doorbell target.

## Dependencies
- Includes `<linux/tracepoint.h>`, `xhci.h`, and `xhci-dbgcap.h`.
- Depends on xHCI structure definitions, USB endpoint helpers, endian conversion helpers, DMA address types, and tracepoint macros.
- Depends on xHCI decode helpers and constants such as `XHCI_MSG_MAX`, `HCC_64BYTE_CONTEXT`, endpoint transfer type constants, and port/TRB/ring fields.
- The bottom include path assumes the source directory is on the compiler include path; the host Makefile provides this for `xhci-trace.o`.

## Integration Points
- Included by xHCI implementation files that emit trace events through generated `trace_xhci_*()` call sites.
- Materialized by `xhci-trace.c`, which defines `CREATE_TRACE_POINTS`.
- Exposes events to Linux tracing tools under the `xhci-hcd` subsystem, enabling low-level inspection of xHCI command, transfer, ring, port, and debug-capability behavior without adding ad hoc logging.
- Debug Capability trace events integrate with `xhci-dbgcap.h` and `struct dbc_request` lifecycle tracing.

## Risks
- Trace event payloads dereference nested pointers such as `urb->dev`, `urb->ep`, `vdev->in_ctx`, `vdev->out_ctx`, and ring segment pointers. Call sites must only trace while those objects are valid.
- Trace payloads must copy hardware fields before printing because the underlying memory can change after the tracepoint fires.
- Format strings and field types must match tracepoint ABI expectations; changing existing event fields can break user-space tracing scripts.
- The `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` block must remain outside the header guard or tracepoint definition generation will fail.
- Decode helpers are used in print paths; changes to decode buffers or message limits can affect trace readability.

## Test/Build Signals
- Build signals include successful tracepoint generation from `xhci-trace.c` with no duplicate definitions and no missing include of `xhci-trace.h` from `define_trace.h`.
- Runtime signals include events visible in tracefs under `events/xhci-hcd/` and formatted output for TRBs, contexts, URBs, rings, PORTSC values, and doorbells.
- Functional tracing can be checked by enabling representative events such as `xhci_urb_enqueue`, `xhci_queue_trb`, `xhci_handle_event`, `xhci_ring_ep_doorbell`, and `xhci_handle_port_status` while exercising USB enumeration and transfers.
