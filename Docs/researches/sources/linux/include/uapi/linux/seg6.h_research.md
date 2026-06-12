# Research: sources/linux/include/uapi/linux/seg6.h

## Purpose
`seg6.h` defines the base IPv6 Segment Routing Header UAPI. It describes the wire format for SRv6 headers and common TLV/flag values used by routing, tunnel, and packet processing code.

## Important APIs/Data Structures
`struct ipv6_sr_hdr` contains next-header, header length, routing type, segments-left, first-segment index, flags, tag, and an inline segment-list array of IPv6 addresses. Segment routing flags include protected, OAM, alert, and HMAC. TLV constants include ingress, egress, opaque, padding, and HMAC. `struct sr6_tlv` defines the generic TLV header, and `sr_has_hmac()` tests the HMAC flag.

## Control Flow
There is no executable flow. Packet producers fill an SRH with segment addresses and optional TLVs; packet receivers update `segments_left`, inspect flags, process TLVs, and route to the next segment according to SRv6 rules.

## Dependencies
The header depends on Linux fixed-width types and `linux/in6.h` for `struct in6_addr`.

## Integration Points
Integration points include IPv6 segment routing, lightweight tunnels, SRv6 local actions, HMAC support, packet analyzers, and routing configuration tools.

## Risks
The SRH has variable length and embedded arrays, so bounds validation is critical. Misinterpreting `hdrlen`, `first_segment`, or TLV length can corrupt packet parsing. HMAC flag handling must align with `seg6_hmac.h` and kernel policy.

## Test/Build Signals
Signals include UAPI builds, SRH encode/decode tests, malformed TLV rejection, route encapsulation tests, and packet captures confirming segment-list and TLV wire format.

