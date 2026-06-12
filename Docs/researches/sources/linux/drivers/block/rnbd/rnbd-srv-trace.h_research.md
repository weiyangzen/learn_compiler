# Research: sources/linux/drivers/block/rnbd/rnbd-srv-trace.h

## Purpose
This header declares trace events for RNBD server session lifecycle and protocol activity, giving visibility into reconnects, session negotiation, open/close requests, and individual RDMA I/O operations.

## Important APIs/Data Structures
- `DECLARE_EVENT_CLASS(rnbd_srv_link_class)` defines shared fields for session create/destroy trace events.
- `TRACE_EVENT(process_rdma)` records direction, protocol version, device ID, sector, flags, byte counts, and priority for each I/O message.
- `TRACE_EVENT(process_msg_sess_info)`, `process_msg_open`, and `process_msg_close` instrument control-plane messages.
- `TRACE_DEFINE_ENUM` plus `show_rnbd_access_mode` make access-mode values readable in traces.

## Control Flow
The header is passive until `rnbd-srv.c` invokes the generated `trace_*` hooks. It mirrors major control-plane checkpoints: session creation, protocol negotiation, device open, device close, and I/O dispatch.

## Dependencies
Depends on `linux/tracepoint.h`, forward declarations for RNBD/RTRS types, and protocol enums and message structs from `rnbd-proto.h`.

## Integration Points
The tracepoints are consumed by `rnbd-srv.c` and materialized by `rnbd-srv-trace.c`. They integrate with the standard kernel tracing stack rather than the RNBD data path directly.

## Risks
Trace schemas must stay aligned with protocol structs and enum meanings. Mismatches can produce misleading diagnostics even when the code still compiles.

## Test/Build Signals
Build success depends on the standard trace header pattern being followed exactly. Runtime observability is available through tracefs/ftrace, but there are no dedicated tests in this subset.
