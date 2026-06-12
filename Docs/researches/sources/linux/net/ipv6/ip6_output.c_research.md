# Research: sources/linux/net/ipv6/ip6_output.c

## Purpose
This file implements core IPv6 transmit, forwarding, route lookup, fragmentation, and corked datagram assembly paths. It is the main bridge between IPv6 sockets or forwarding decisions and `dst_output()`/neighbor output.

## Important APIs/data structures
- `ip6_output()`, `ip6_xmit()`, `ip6_send_skb()`, `ip6_push_pending_frames()`, and `ip6_make_skb()` are outbound entry points for locally generated IPv6 traffic.
- `ip6_forward()` handles router forwarding, redirects, hop-limit decrement, proxy NDP handoff, XFRM forwarding policy, PMTU errors, and `NF_INET_FORWARD`.
- `ip6_fragment()`, `ip6_fraglist_init()`, `ip6_fraglist_prepare()`, `ip6_frag_init()`, and `ip6_frag_next()` build RFC-compliant IPv6 fragments and export helpers for tunnel/GSO users.
- `ip6_dst_lookup()`, `ip6_dst_lookup_flow()`, and `ip6_sk_dst_lookup_flow()` perform route lookup, source address selection, optional socket dst-cache validation, and XFRM route lookup.
- `struct inet_cork_full`, `struct inet6_cork`, `struct ipv6_txoptions`, `struct ipcm6_cookie`, `struct flowi6`, `struct ip6_frag_state`, and `struct ip6_fraglist_iter` carry per-send state.

## Control flow
Local output from transport callers commonly enters `ip6_xmit()` for already built skbs or `ip6_append_data()`/`ip6_make_skb()` for corked datagrams. `ip6_xmit()` reserves headroom, pushes extension headers, fills the IPv6 header, checks MTU, runs L3 master handling and `NF_INET_LOCAL_OUT`, then reaches dst output. Corked sends duplicate sticky options into the cork, append payload into one or more skbs, later collapse the write queue into a final skb in `__ip6_make_skb()`, push headers/options, then call `ip6_local_out()` through `ip6_send_skb()`.

Forwarded packets enter `ip6_forward()`, which rejects non-forwardable input, checks XFRM policy, handles router-alert sockets, hop-limit expiry, proxy-NDP local delivery, redirect generation, source-address sanity, PMTU-too-big handling, and netfilter forwarding before output. Final egress goes through `ip6_output()`, `ip6_finish_output()`, fragmentation/GSO handling, optional lightweight tunnel redirect, neighbor lookup, and `neigh_output()`.

## Dependencies
The file depends on core IPv6 helpers, route/dst APIs, neighbor discovery, raw IPv6 router-alert delivery, multicast routing detection, ICMPv6, XFRM policy and route lookup, cgroup BPF egress, netfilter IPv6 hooks, L3 master devices, lightweight tunnels, GSO/checksum helpers, and socket cork/page-frag memory accounting.

## Integration points
Transports such as TCP, UDP, SCTP, ICMPv6, and raw IPv6 use these APIs to build and send packets. Tunnels and multicast routing reuse fragmentation/output helpers. `ipv6_sockglue.c` affects this file through socket options such as hop limit, PMTU discovery, autolabel, sticky tx options, and router-alert registration. Netfilter, BPF, XFRM, LWT, neighbor discovery, and route cache code all observe or modify packets along this path.

## Risks
Fragmentation is sensitive to extension-header placement, first-fragment header-chain requirements, 8-byte alignment, skb cloning, and socket ownership accounting. Corked send logic has many memory-accounting, zerocopy, splice, timestamp, and checksum paths where partial failure must unwind correctly. Forwarding has security-sensitive source-address rejection and policy checks. Route lookup must avoid stale socket dst caches and handle source-specific routing, v4-mapped addresses, optimistic DAD, and XFRM reroute after SNAT.

## Test/build signals
Build with IPv6, XFRM, netfilter, cgroup BPF, LWT, L3 master, optimistic DAD, and GSO-enabled configurations. Runtime signals include TCP/UDP/ICMPv6 send, corked and uncorked datagrams, MSG_MORE, MSG_ZEROCOPY, MSG_SPLICE_PAGES, extension headers, route cache reuse, forwarded traffic, redirects, proxy NDP, multicast loopback, PMTU errors, GSO larger than MTU, local fragmentation, and fragment-list fast path.
