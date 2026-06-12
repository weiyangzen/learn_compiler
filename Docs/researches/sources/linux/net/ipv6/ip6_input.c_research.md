# Research: sources/linux/net/ipv6/ip6_input.c

## Purpose
`ip6_input.c` implements the IPv6 packet receive path from L2 handoff through prerouting, route input, local delivery, protocol dispatch, and multicast local/forwarding handling.

## Important APIs/Data Structures
Core entry points are `ipv6_rcv()`, `ipv6_list_rcv()`, `ip6_rcv_finish()`, `ip6_input()`, `ip6_protocol_deliver_rcu()`, and `ip6_mc_input()`. Internal helpers include `ip6_rcv_core()`, `ip6_rcv_finish_core()`, `tcp_v6_early_demux()`, and batched-list finish helpers.

The file works heavily with `struct sk_buff`, `struct ipv6hdr`, `struct inet6_skb_parm` via `IP6CB(skb)`, `struct inet6_protocol`, IPv6 dst entries, and per-interface IPv6 configuration.

## Control Flow
`ipv6_rcv()` calls `ip6_rcv_core()` to validate the frame, update stats, clear control block state, set ingress interface, pull/trim the IPv6 header and payload, reject invalid source/destination cases, parse Hop-by-Hop options when present, and orphan the skb when needed. It then enters the IPv6 prerouting netfilter hook and finishes with route input and `dst_input()`.

`ipv6_list_rcv()` performs the same core validation for skb lists, groups packets by device/net namespace, runs list netfilter hooks, and uses route hints to avoid repeated route lookups for identical destinations when safe.

Local input enters `ip6_input()`, runs the local-in netfilter hook, and calls `ip6_input_finish()`. Protocol delivery in `ip6_protocol_deliver_rcu()` parses extension-header handlers, enforces final-protocol behavior, calls raw IPv6 delivery, performs multicast membership checks, applies XFRM policy, and dispatches registered protocol handlers such as TCP and UDP.

`ip6_mc_input()` updates multicast stats, handles VRF/sdif device lookup, optionally clones or redirects multicast packets to IPv6 multicast routing, and locally delivers only when the interface is subscribed or the packet is MLD.

## Dependencies
The file depends on netfilter IPv6 hooks, IPv6 routing, raw IPv6, transport protocol tables, XFRM policy, addrconf/device configuration, multicast routing, early demux for TCP/UDP, L3 master device support, and drop-reason accounting.

## Integration Points
This is the main receive integration point for IPv6 packets registered with the network stack. It calls `ip6_route_input()`, `dst_input()`, `raw6_local_deliver()`, protocol handlers in `inet6_protos[]`, multicast router input, and netfilter hooks at prerouting and local-in.

## Risks
Header validation and skb trimming must happen before extension-header parsing and protocol dispatch. Route-hint reuse is disabled when source-sensitive routes, custom rules, or multipath flags require full lookup. Final-protocol resubmission protects against unsafe encapsulation recursion. Multicast and loopback address rules enforce RFC constraints and must not be relaxed casually.

## Test/Build Signals
Build signals include IPv6, netfilter, TCP/UDP, XFRM, and optional multicast routing. Runtime signals include valid/invalid IPv6 receive, batched receive, early demux route caching, Hop-by-Hop option parsing, raw socket delivery, unknown next-header ICMPv6 errors, XFRM policy drops, multicast local delivery, and multicast forwarding.
