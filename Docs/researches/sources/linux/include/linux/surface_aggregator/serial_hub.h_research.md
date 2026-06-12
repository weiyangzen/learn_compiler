# Research: sources/linux/include/linux/surface_aggregator/serial_hub.h

## Purpose
This header defines the low-level Surface Serial Hub protocol used by SSAM. It describes raw SSH frames, command payloads, packet transport objects, request transport objects, priorities, IDs, CRC handling, and protocol constants.

## Important APIs/Data Structures
Protocol objects include `struct ssh_frame`, `struct ssh_command`, and `struct ssam_span`. Transport objects include `struct ssh_packet`, `struct ssh_packet_ops`, `struct ssh_request`, and `struct ssh_request_ops`. Constants and helpers cover frame types, command message length, raw-message offsets, CRC calculation via `ssh_crc()`, reserved event request IDs, target IDs, target categories, packet priorities, packet flags, and request flags.

## Control Flow
An SSH message starts with synchronization bytes, then a frame, frame CRC, optional command payload, and payload CRC. A high-level request embeds a packet; packet submission manages queue, pending, transmitting, ACK, cancellation, and completion state. Request submission adds response tracking on top, where request IDs match responses or reserved event IDs. Reference counting flows through `ssh_packet_get()/put()` and request wrappers.

## Dependencies
The header depends on `linux/crc-itu-t.h`, `linux/kref.h`, `linux/ktime.h`, `linux/list.h`, and `linux/types.h`. It uses endian-annotated types, packed protocol structures, krefs, list nodes, and kernel time values.

## Integration Points
This is consumed by `controller.h` and the Surface Aggregator implementation. It integrates with the UART/transport code that queues packets, handles ACK/NAK, retransmits, dispatches events, and completes requests.

## Risks
The raw data setters do not copy buffers; callers must keep buffers valid and immutable until release callbacks run. Request IDs below the reserved event range are interpreted specially. Packed layout and static size assertions are ABI-critical. Priority encoding only stores four bits of retry count.

## Test/Build Signals
Build signals include static assertions for frame and command sizes and compilation of controller users. Runtime signals include correct CRC verification, ACK/NAK behavior, timeout handling, request/response matching, event dispatch for reserved IDs, and reference-counted release callbacks.
