# Research: sources/linux/net/ipv6/ip6_offload.c

## Purpose
`ip6_offload.c` implements IPv6 GSO/GRO offload support, including extension-header parsing for segmentation/aggregation and offload registration for IPv6, SIT/IP6IP6, IP4-in-IP6, TCPv6, UDPv6, and IPv6 extension headers.

## Important APIs/Data Structures
Important functions are `ipv6_gso_segment()`, `ipv6_gro_receive()`, `ipv6_gro_complete()`, `ipv6_gso_pull_exthdrs()`, `ipv6_gro_pull_exthdrs()`, and `ipv6_exthdrs_len()`. The file defines `net_offload` callback tables for SIT, IP4-in-IP6, and IP6-in-IP6, and initializes `net_hotdata.ipv6_packet_offload`.

It includes `tcpv6_offload.c` directly and refers to `inet6_offloads[]`, `net_hotdata.tcpv6_offload`, and `net_hotdata.udpv6_offload`.

## Control Flow
GSO segmentation resets network headers, pulls the IPv6 header, handles encapsulation feature masks, walks GSO-capable extension headers, dispatches to the next protocol's `gso_segment`, then fixes payload lengths and fragment offsets for UDP fragmentation cases on every segment.

GRO receive validates/pulls the IPv6 header, records network offsets, finds either a direct next-protocol GRO handler or pulls extension headers first, compares source/destination/flow header fields against existing GRO candidates, posts checksum pull state, protects against recursion, and dispatches to TCP, UDP, or generic protocol GRO handlers.

GRO completion sets inner protocol/header state for encapsulated packets, updates payload length, advances past extension headers, and calls TCPv6, UDPv6, or protocol-specific completion callbacks. Init registers the packet offload and tunnel offloads at `fs_initcall`.

## Dependencies
The file depends on netdevice offload core, skb GSO/GRO metadata, IPv6 protocol offload tables, TCP/UDP offload implementations, extension-header offload registration, and generic INET offload support.

## Integration Points
Device receive/transmit offload paths call the packet offload callbacks registered for `ETH_P_IPV6`. Tunnel protocols use the SIT/IP6IP6/IP4IP6 offload callbacks. TCPv6 and UDPv6 offload initialization is coordinated through this file.

## Risks
Extension-header parsing must match between GSO and GRO length calculations or packets may be segmented/merged with inconsistent headers. GRO flow matching intentionally ignores payload length and traffic class but checks version/flow label/source/destination/next header and extension bytes. Encapsulation level and GSO type checks prevent wrong tunnel offload callbacks from processing packets.

## Test/Build Signals
Build signals include IPv6 offload code plus TCPv6, UDPv6, and extension-header offload init. Runtime signals include TCPv6/UDPv6 GRO and GSO, IPv6 packets with extension headers, SIT/IP6IP6/IP4IP6 encapsulation offloads, UDP fragmentation GSO, and correct payload lengths after segmentation/completion.
