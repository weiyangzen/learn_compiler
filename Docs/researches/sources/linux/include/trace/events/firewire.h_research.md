# Research: sources/linux/include/trace/events/firewire.h

## Purpose
This header defines the `firewire` trace system for IEEE 1394 core activity. It traces asynchronous request/response packets, PHY packets, bus reset arrangement/handling, self-ID decoding, and isochronous context allocation, queueing, start/stop/flush, and completion handling.

## Important APIs/data structures
The trace contracts use transaction IDs, card indexes, generations, speed codes, async packet headers/data, `struct fw_iso_context`, and `struct fw_iso_packet`. Helper macros decode async headers (destination, tlabel, tcode, source, offset, rcode), PHY self-ID packet fields, isochronous tag flags, and completion causes. Event classes group outbound async initiation, outbound completion, inbound async packets, bus reset arrangement, isochronous context destroy/stop/flush/completion, inbound starts, and single-channel completions.

## Control flow
Async events copy fixed four-quadlet headers and dynamic payload quadlets before formatting request or response fields. PHY events snapshot packet quadlets and completion status. Bus reset events record generation, short-reset intent, local node ID, bus-manager abdication, and self-ID arrays. Isochronous events are guarded with `TRACE_EVENT_CONDITION` or `DEFINE_EVENT_CONDITION` so transmit, receive, and receive-multichannel events only fire for matching `ctx->type`. Queue and completion events copy packet headers or completion headers into dynamic arrays.

## Dependencies
The header includes `<linux/tracepoint.h>`, `<linux/firewire.h>`, and `<linux/firewire-constants.h>`. It also depends on macros defined in FireWire driver headers/source files, specifically packet-header and PHY-packet definitions, plus helpers such as `self_id_sequence_get_port_capacity()` and `self_id_sequence_get_port_status()`.

## Integration points
Core FireWire transaction, bus-management, and isochronous streaming code emits these events. They provide packet-level observability for request/response flow, bus reset diagnosis, self-ID topology parsing, and streaming context lifecycles.

## Risks
The header intentionally uses protocol bitfield macros whose definitions live outside the trace header; missing include order or renamed macros can break builds. Dynamic arrays copy packet data, so high-rate async or isochronous tracing can be expensive. Some events expose raw packet contents and kernel context pointers.

## Test/build signals
Build FireWire core with tracing enabled to validate external macro visibility and trace macro expansion. Runtime checks should enable `firewire:*` during async transactions, bus resets, self-ID processing, and isochronous transmit/receive setup, queue, flush, and completions. Conditional events should be tested for each context type.
