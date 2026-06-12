# Research: sources/linux/drivers/hv/hv_trace.h

## Purpose
`hv_trace.h` declares the Hyper-V VMBus tracepoint set. It gives observability for channel protocol messages, offers/rescinds, open/close, GPADL setup/teardown, version negotiation, transport connect, CPU rebinding, relid release, channel scheduling, event signaling, and callback dispatch.

## Important APIs/Data Structures
- `TRACE_SYSTEM hyperv` groups events under the Hyper-V trace system.
- `vmbus_hdr_msg` is an event class for generic channel-message-header events.
- `vmbus_channel` is an event class for channel relid-only events.
- Individual events include `vmbus_onoffer`, `vmbus_onoffer_rescind`, `vmbus_onopen_result`, `vmbus_ongpadl_created`, `vmbus_onmodifychannel_response`, `vmbus_ongpadl_torndown`, `vmbus_onversion_response`, `vmbus_request_offers`, `vmbus_open`, `vmbus_close_internal`, `vmbus_establish_gpadl_header`, `vmbus_establish_gpadl_body`, `vmbus_teardown_gpadl`, `vmbus_negotiate_version`, `vmbus_release_relid`, `vmbus_send_tl_connect_request`, `vmbus_send_modifychannel`, `vmbus_chan_sched`, `vmbus_setevent`, and `vmbus_on_event`.
- `export_guid()` is used to copy GUIDs into trace entries for printable `%pUl` output.

## Control Flow
This header has build-time tracepoint declarations rather than normal runtime logic. With `CREATE_TRACE_POINTS` defined in one C file, the trace macros instantiate storage and generated helper functions. Other C files include the header normally and call generated `trace_vmbus_*()` helpers at relevant protocol points.

## Dependencies
The header depends on Linux tracepoint infrastructure and VMBus structure declarations being visible before inclusion. It sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` so `trace/define_trace.h` can locate the header.

## Integration Points
`channel_mgmt.c`, `connection.c`, and other VMBus channel operations use these tracepoints to expose host protocol state transitions, sent messages, received responses, and relid/channel scheduling details. `hv_trace.c` is the tracepoint instantiation unit.

## Risks
Tracepoint fields must match the underlying structures; stale fields can break builds or produce misleading diagnostics. Adding large payloads would increase tracing overhead, but this file keeps entries compact. The include guard must permit `TRACE_HEADER_MULTI_READ` for trace generation.

## Test/Build Signals
Signals include successful tracepoint macro expansion, tracefs events under the `hyperv` system, readable format files for each event, and useful traces during VMBus negotiation, channel open, GPADL setup, and rescind scenarios.
