# Research: sources/linux/include/uapi/linux/dccp.h

## Purpose
This header defines UAPI packet header layouts, option/feature numbers, reset codes, control-message types, queue policies, and socket options for the Datagram Congestion Control Protocol.

## Important APIs/Data Structures
Packet layouts include `struct dccp_hdr`, `struct dccp_hdr_ext`, `struct dccp_hdr_request`, `struct dccp_hdr_ack_bits`, `struct dccp_hdr_response`, and `struct dccp_hdr_reset`. `enum dccp_pkt_type` defines packet classes, and `dccp_packet_hdr_len()` returns the per-type subheader length. Additional enums define reset codes, option numbers, CCIDs, feature numbers, cmsg types, dequeueing policies, and socket options.

## Control Flow
DCCP packet processing reads the generic header, checks the packet type and sequence-number width, optionally reads extension and type-specific subheaders, then parses options and feature negotiation. Socket users configure services, checksum coverage, CCIDs, queue policy, and CCID-specific information through socket options.

## Dependencies
The header depends on Linux fixed-width types and architecture byte-order definitions because several header fields are bitfields whose order depends on endianness.

## Integration Points
It integrates the DCCP protocol stack, socket API users, packet parsers, congestion-control CCID implementations, and protocol diagnostics.

## Risks
Bitfield layout is architecture-sensitive and guarded by byte-order macros. Packet type determines subheader length, so parser mistakes cause misaligned option parsing. Several option and feature ranges are reserved or CCID-specific.

## Test/Build Signals
Build signals include successful inclusion with valid byte-order definitions. Runtime signals include correct packet header parsing for 24-bit and 48-bit sequence numbers, expected socket option behavior, and protocol conformance for request/response/ack/reset packets.
