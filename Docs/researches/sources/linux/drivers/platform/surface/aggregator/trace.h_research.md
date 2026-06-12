# Research: sources/linux/drivers/platform/surface/aggregator/trace.h

## Purpose

This header defines tracepoints for SSAM/SSH packet, request, frame, command, allocation, timeout, and error-injection activity. It turns protocol state into readable trace output while avoiding direct pointer exposure through stable pointer-derived UIDs.

## Important APIs/Data Structures

- `TRACE_DEFINE_ENUM()` publishes frame types, packet flags, request flags, target categories, and related constants to tracing tools.
- Helper functions include `ssam_trace_ptr_uid()`, `ssam_trace_get_packet_seq()`, `ssam_trace_get_request_id()`, and request field readers for TID/SID/TC.
- Formatting macros such as `ssam_show_frame_type()`, `ssam_show_packet_state()`, `ssam_show_request_state()`, `ssam_show_ssh_tid()`, and `ssam_show_ssh_tc()` convert numeric protocol fields to trace strings.
- Event classes cover frames, commands, packets, packet status, requests, request status, allocations/frees, pending counts, and raw data lengths.
- Concrete events include `ssam_rx_frame_received`, `ssam_rx_response_received`, `ssam_packet_submit`, `ssam_packet_resubmit`, `ssam_packet_complete`, `ssam_request_submit`, `ssam_request_complete`, timeout reapers, error-injection events, and allocation/free events.

## Control Flow

- The packet and request layers call tracepoints at state transitions such as submit, resubmit, timeout, cancel, complete, RX frame/command receipt, and error injection.
- Tracepoint fast assignment extracts state fields with `READ_ONCE()` where concurrent state mutation is expected.
- Packet and request UIDs are generated from formatted pointer text and copied into fixed-size trace fields.
- The file ends with `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` so this header can instantiate the tracepoints when included from the trace definition translation unit.

## Dependencies

- Uses Linux tracepoint infrastructure, unaligned access helpers, and Surface Aggregator protocol definitions.
- Requires `struct ssh_frame`, `struct ssh_command`, `struct ssh_packet`, and `struct ssh_request` layouts from `<linux/surface_aggregator/serial_hub.h>`.
- Relies on protocol offset macros such as `SSH_MSGOFFSET_FRAME()` and `SSH_MSGOFFSET_COMMAND()`.

## Integration Points

- `ssh_packet_layer.c` and `ssh_request_layer.c` include this header to emit transport observability.
- Kernel tracing consumers can enable the `surface_aggregator` trace system for debugging packet/request lifetimes and failures.
- Error-injection tracepoints align with the optional `CONFIG_SURFACE_AGGREGATOR_ERROR_INJECTION` paths in the transport layers.

## Risks

- Trace helper field extraction assumes packet data length is at least the required protocol message size; short packets are mapped to `N/A` sentinel values.
- Trace string mappings must stay synchronized with protocol enum values and flag definitions.
- Pointer UID generation depends on formatted `%p` output length assumptions guarded by a build bug check; it intentionally does not expose full raw addresses.
- Trace output is diagnostic only and must not be used as a synchronization or correctness dependency.

## Test/Build Signals

- Build signal: tracepoint compilation validates event field types and protocol structure access.
- Runtime signal: enabling `surface_aggregator:*` tracepoints should show packet/request UIDs progressing through submit, transmit, ACK/response, completion, and release.
- Diagnostic signal: timeout and error-injection tracepoints should appear when packet or request recovery paths are forced.
