# Research: sources/linux/include/net/pfcp.h

## Purpose
Defines Packet Forwarding Control Protocol encapsulation headers, metadata, headroom constants, and small SKB header accessors.

## Important APIs/Data Structures
`struct pfcphdr`, node/session header views, `struct pfcp_metadata`, PFCP port/headroom constants, `pfcp_hdr`, `pfcp_hdr_node`, `pfcp_hdr_session`, and `netif_is_pfcp`.

Source inventory: 4 structs, 1 enums, 0 callback typedefs, 7 macros, and 4 function declarations or inline helpers. Representative structs: `pfcphdr`, `pfcphdr_node`, `pfcphdr_session`, `pfcp_metadata`. Representative enums: `(anonymous)`. Representative macros: `PFCP_PORT`, `PFCP_SEID_FLAG`, `PFCP_MP_FLAG`, `PFCP_VERSION_MASK`, `PFCP_HLEN`, `PFCP_HEADROOM`, `PFCP6_HEADROOM`. Representative functions/helpers: `pfcp_hdr`, `pfcp_hdr_node`, `pfcp_hdr_session`, `netif_is_pfcp`.

## Control Flow
Code interprets the skb transport header as PFCP, selects the node or session view according to flags, and uses metadata while encapsulating over IPv4 or IPv6 UDP.

## Dependencies
The header includes `<uapi/linux/if_ether.h>`, `<net/dst_metadata.h>`, `<linux/netdevice.h>`, `<uapi/linux/ipv6.h>`, `<net/udp_tunnel.h>`, `<uapi/linux/udp.h>`, `<uapi/linux/ip.h>`, `<linux/string.h>`, `<linux/types.h>`, `<linux/bits.h>`. Its include guard is `_PFCP_H_`. Conditional build behavior is present through `#ifdef`.

## Integration Points
Used by PFCP tunnel/netdevice code and UDP/IP encapsulation paths that need PFCP session IDs or node messages.

## Risks
Header length depends on flags. Treating a node header as a session header or miscomputing headroom can read past packet data or build invalid UDP encapsulation.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/pfcp.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
