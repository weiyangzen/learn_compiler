# Research: sources/linux/tools/include/uapi/linux/seg6.h

## Purpose
This header defines UAPI structures and constants for IPv6 Segment Routing Header (SRH) data and lightweight tunnel encapsulation attributes.

## Important APIs/Data Structures
`struct ipv6_sr_hdr` models the SRH with routing type, segments left, first segment, flags, tag, and a flexible segment list. Flag definitions include `SR6_FLAG1_*` and `SR6_FLAG4_*`. TLV constants include ingress/egress timestamp, opaque container, padding, and HMAC. Encap mode constants include inline, encapsulation, L2 encapsulation, red variants, and `SEG6_IPTUN_MODE_MAX`.

## Control Flow
There is no implementation flow. Network stack and user tools use these definitions to encode SRH payloads and route attributes; actual packet processing is performed by IPv6 segment-routing code.

## Dependencies
The file includes `<linux/types.h>` and `<linux/in6.h>` for fixed-width types and IPv6 address structures.

## Integration Points
It integrates with route configuration through rtnetlink encapsulation attributes, with `seg6_local.h` local actions, and with iproute2 segment-routing commands.

## Risks
SRH parsing is packet-wire-format-sensitive. Flexible arrays and TLV length fields require strict bounds checking. Encap mode values are ABI-visible, so new modes must be appended without changing existing numbering.

## Test/Build Signals
Header compilation validates type dependencies. Runtime validation requires route add/dump tests with SRv6 encap modes and packet-level tests that verify SRH serialization and TLV handling.
