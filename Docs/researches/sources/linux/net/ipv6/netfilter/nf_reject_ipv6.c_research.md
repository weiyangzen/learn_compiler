# Research: sources/linux/net/ipv6/netfilter/nf_reject_ipv6.c

## Purpose
This file is the IPv6 reject core for netfilter. It builds and sends TCP reset packets and ICMPv6 destination-unreachable packets in response to rejected IPv6 traffic.

## Important APIs/Data Structures
Exported APIs include `nf_reject_skb_v6_tcp_reset()`, `nf_reject_skb_v6_unreach()`, `nf_send_reset6()`, and `nf_send_unreach6()`. Internal helpers validate IPv6 headers, locate TCP headers through extension headers, build replacement IPv6 and TCP headers, validate checksums, and fill skb dst state when needed.

## Control Flow
For TCP reset skb construction, the code validates the old IPv6 header, extracts a non-RST TCP header with valid checksum, allocates a new skb, writes a reversed IPv6 header, writes a TCP RST header with correct seq/ack handling, and sets payload length. `nf_send_reset6()` additionally routes the reset using source/destination reversed flow fields, applies xfrm lookup, attaches conntrack state, marks the original connection closing, and sends through `ip6_local_out()` or a bridge-specific direct transmit path. ICMPv6 unreachable construction avoids replying to unreachable messages, includes up to 1220 bytes of the invoking packet, computes ICMPv6 checksum, and sends via `icmpv6_send()` in the direct send helper.

## Dependencies
It depends on IPv6 routing, xfrm, checksum helpers, ICMPv6, TCP header parsing, bridge netfilter optional handling, security flow classification, and conntrack attachment helpers.

## Integration Points
`nft_reject_ipv6.c` uses `nf_send_reset6()` and `nf_send_unreach6()`. Other reject targets can use the exported skb-construction helpers. The bridge path integrates with bridge netfilter to preserve expected Ethernet source/destination behavior for bridged rejects.

## Risks
Reject generation must avoid responding to invalid packets, non-unicast TCP reset sources/destinations, existing TCP RSTs, bad checksums, and ICMPv6 unreachable loops. Routing/xfrm failures simply suppress the reject. Bridge handling has different transmission semantics and must preserve MAC header correctness.

## Test/Build Signals
Signals include TCP reject rules producing valid RSTs, ICMPv6 reject rules producing correct unreachable codes and checksums, no response to bad checksums or RSTs, successful behavior with extension headers, and bridge netfilter tests preserving expected L2 headers.
