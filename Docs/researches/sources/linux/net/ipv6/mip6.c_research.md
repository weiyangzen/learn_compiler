# Research: sources/linux/net/ipv6/mip6.c

## Purpose
`mip6.c` implements the Mobile IPv6 transformation glue for route optimization. It registers XFRM types for Destination Options with Home Address Option and Routing Header type 2, and it registers a raw IPv6 Mobility Header filter that rejects malformed MH packets early.

## Important APIs/Data Structures
Important APIs include `xfrm_register_type`, `xfrm_unregister_type`, `rawv6_mh_filter_register`, and `rawv6_mh_filter_unregister`. The key XFRM descriptors are `mip6_destopt_type` and `mip6_rthdr_type`, both `struct xfrm_type`. Packet structures include `struct ip6_mh`, `struct ipv6_destopt_hdr`, `struct ipv6_destopt_hao`, and `struct rt2_hdr`. `struct mip6_report_rate_limiter` suppresses duplicate kernel reports by timestamp, interface, source, and destination.

## Control Flow
Module init registers the destination-options XFRM type, then the routing-header XFRM type, then the rawv6 MH filter; failure unwinds in reverse. The MH filter reads the Mobility Header, validates declared length against message type, and requires `ip6mh_proto == IPPROTO_NONE`, sending parameter-problem ICMPv6 on protocol-level errors. Output transforms push the network header, insert the route-optimization header, and rewrite the IPv6 source or destination from `x->coaddr`. Input transforms verify that the packet address matches the configured care-of address. Destination-option rejection may call `km_report` with rate limiting.

## Dependencies
The file depends on IPv6 core skb/header helpers, ICMPv6 error generation, rawv6 delivery hooks, XFRM state management, netlink extended acks, and Mobile IPv6 protocol constants from `<net/mip6.h>`.

## Integration Points
It integrates with the XFRM subsystem as AF_INET6 protocol handlers for `IPPROTO_DSTOPTS` and `IPPROTO_ROUTING`, and with raw IPv6 sockets through the Mobility Header filter. Module aliases advertise the XFRM types for autoloading.

## Risks
Header rewriting uses skb head movement and fields stored in XFRM state, so incorrect header length, mode, or care-of-address configuration can corrupt packet semantics. The rate limiter is global rather than per-netns. MH length validation is protocol-specific; missing new MH type lengths would cause newer message types to be treated conservatively.

## Test/Build Signals
Build success requires XFRM, rawv6, and Mobile IPv6 headers. Runtime signals include the init log `Mobile IPv6`, successful XFRM type registration, `-EAGAIN` on registration failure, ICMPv6 parameter-problem generation for bad MH fields, and route-optimization packets containing HAO or RH2 headers of the expected lengths.
