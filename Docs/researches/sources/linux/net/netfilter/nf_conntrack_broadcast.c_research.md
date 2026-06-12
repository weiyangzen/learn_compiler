# Research: sources/linux/net/netfilter/nf_conntrack_broadcast.c

## Purpose
`nf_conntrack_broadcast.c` provides a helper utility for protocols that send local broadcast requests and expect replies from hosts in the broadcast subnet. It creates a permanent expectation matching replies from the local subnet back to the original requester.

## Important APIs/Data Structures
The exported API is `nf_conntrack_broadcast_help(struct sk_buff *skb, struct nf_conn *ct, enum ip_conntrack_info ctinfo, unsigned int timeout)`. It uses the master connection's `struct nf_conn_help`, helper metadata, `struct nf_conntrack_expect`, the skb route, and the primary IPv4 address mask from the output device.

## Control Flow
The helper only proceeds for locally generated packets in the same net namespace, routed as IPv4 broadcast, and in the original direction. It finds the primary interface address whose broadcast address matches the packet destination, derives the subnet mask, allocates an expectation, initializes it from the reply tuple, optionally fixes the source UDP port from the helper, sets source address and port masks, marks the expectation permanent, attaches helper information, registers it, then refreshes the master timeout.

## Dependencies
It depends on IPv4 routing state, `in_device` address lists under RCU, skb socket ownership, conntrack helper state, expectation APIs, and conntrack zones when enabled.

## Integration Points
Protocol-specific helpers can call this function from their packet helpers to support broadcast discovery flows. The expectation is matched by conntrack core when replies arrive, and the master timeout is extended to keep the association alive.

## Risks
The function is IPv4-specific and assumes a valid broadcast route and primary interface address. It silently accepts packets when any prerequisite is missing, so missing expectations can be hard to diagnose. Permanent expectations must be cleaned up with the master helper state; otherwise they could overmatch subnet replies. The helper ignores expectation insertion errors.

## Test/Build Signals
Build coverage requires IPv4 conntrack helper support. Runtime signals include expectation creation only for local broadcast original-direction packets, correct subnet mask matching, correct helper UDP port propagation, timeout refresh, and no expectation creation for secondary addresses, non-broadcast routes, foreign namespaces, or reply-direction traffic.
