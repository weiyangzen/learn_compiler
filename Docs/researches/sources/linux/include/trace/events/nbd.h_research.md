# Research: sources/linux/include/trace/events/nbd.h

## Purpose
Defines the `nbd` trace system for Network Block Device transport progress and request submission diagnostics.

## Important APIs/Data Structures
`DECLARE_EVENT_CLASS(nbd_transport_event)` backs `nbd_header_sent`, `nbd_payload_sent`, `nbd_header_received`, and `nbd_payload_received`. `DECLARE_EVENT_CLASS(nbd_send_request)` defines request-level fields and may use `DEFINE_EVENT_WRITABLE` where available.

## Control Flow
Transport call sites emit header/payload events as bytes are sent or received; request call sites snapshot request cookie, command, handle, sector/length, and error-related state. The shared event class keeps the wire-progress tracepoint layouts consistent.

## Dependencies
Includes `linux/tracepoint.h` and relies on NBD request/transport types supplied by the including C files. Conditional `DEFINE_EVENT_WRITABLE` support changes how writable request events are declared.

## Integration Points
NBD client code can include this header to expose `nbd:*` probes for correlating socket I/O with block request lifecycles. The generated trace names provide stable points for tracing tools without adding logging in the hot path.

## Risks
Transport traces can be high volume under large I/O. Request handles and cookies must be copied before request reuse. Conditional writable-event support means tracepoint capabilities can vary with trace infrastructure configuration.

## Test/Build Signals
Build signals are successful trace generation despite the conditional writable event block. Runtime signals are ordered header/payload send/receive events around NBD traffic and matching request identifiers.
