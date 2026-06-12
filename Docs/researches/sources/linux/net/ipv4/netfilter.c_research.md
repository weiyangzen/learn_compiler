# Research: sources/linux/net/ipv4/netfilter.c

## Purpose
Provides IPv4-specific netfilter routing helpers used after packet mangling, NAT, queueing, or rejection changes packet fields. It reroutes an skb based on its modified IPv4 header and exposes a route lookup callback for netfilter subsystems.

## Important APIs/Data Structures
Exports `ip_route_me_harder(struct net *net, struct sock *sk, struct sk_buff *skb, unsigned int addr_type)` and `nf_ip_route(struct net *net, struct dst_entry **dst, struct flowi *fl, bool strict)`. Important data structures are `struct flowi4`, `struct rtable`, skb dst references, `struct flow_keys`, and optional XFRM session state.

## Control Flow
`ip_route_me_harder` derives source address policy from `addr_type`, socket binding, l3mdev, mark, DSCP, and early flow dissection. It runs `ip_route_output_key`, replaces the skb dst, applies XFRM lookup when needed, and expands skb headroom if the output device hard-header length increased. `nf_ip_route` is a thin wrapper around `ip_route_output_key` that returns the dst entry.

## Dependencies
Depends on IPv4 routing, fib rules flow dissection, skb dst management, l3mdev, socket flow flags, XFRM when enabled, and netfilter queue/NAT/mangle callers.

## Integration Points
Called by IPv4 netfilter modules such as mangle and NAT after headers, marks, or addresses change. `nf_ip_route` is registered as the IPv4 route callback for generic netfilter code needing a family-specific route lookup.

## Risks
Rerouting must preserve valid skb ownership and dst references. Source-address selection is delicate for locally generated packets, foreign-source reject resets, l3mdev, and policy routing. XFRM lookup can replace the dst again and may fail after the original route succeeded. Headroom expansion failures translate to `-ENOMEM` and packet drop by callers.

## Test/Build Signals
Builds with IPv4 netfilter support. Runtime signals include mangle `LOCAL_OUT` rules that alter mark/TOS/address and trigger reroute, NAT local-output paths, XFRM policy interactions, and absence of skb headroom failures on devices with larger link-layer headers.
