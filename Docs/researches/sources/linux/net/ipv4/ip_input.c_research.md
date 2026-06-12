# Research: sources/linux/net/ipv4/ip_input.c

## Purpose

`ip_input.c` is the IPv4 receive path from link-layer packet entry to route input, forwarding, or local protocol delivery. It validates IPv4 headers, trims frames, clears skb control state, applies netfilter pre-routing/local-in hooks, performs early demux for TCP/UDP, handles IP options and source routing, defragments local fragments, dispatches Router Alert packets, delivers to raw and registered protocol handlers, and optimizes batched receive with route hints.

## Important APIs/Data Structures

- Public entry points are `ip_rcv()`, `ip_list_rcv()`, `ip_local_deliver()`, `ip_protocol_deliver_rcu()`, and `ip_call_ra_chain()`.
- Local helpers include `ip_rcv_core()`, `ip_rcv_finish_core()`, `ip_rcv_finish()`, `ip_local_deliver_finish()`, `ip_rcv_options()`, `tcp_v4_early_demux()`, `ip_extract_route_hint()`, and list receive finish helpers.
- Key data structures are `struct sk_buff`, `struct iphdr`, `struct rtable`, `struct net_protocol`, `struct ip_ra_chain`, `struct ip_options`, and `struct inet_skb_parm` stored in `IPCB(skb)`.

## Control Flow

- `ip_rcv()` calls `ip_rcv_core()` for basic validation and then invokes `NF_INET_PRE_ROUTING`, with `ip_rcv_finish()` as the continuation.
- `ip_rcv_core()` drops `PACKET_OTHERHOST`, updates input stats, ensures a private skb, pulls enough header bytes, validates IPv4 version/IHL/checksum/total length, trims padding to `tot_len`, sets transport header, clears `IPCB`, records input interface, and orphans any non-prefetched socket.
- `ip_rcv_finish_core()` optionally uses a route hint, runs early demux for non-fragment TCP/UDP when sysctls allow it, performs route input if no valid dst exists, accounts route classid stats, compiles and processes IP options, and enforces drop of unicast IP packets received in L2 broadcast/multicast when configured.
- `ip_rcv_finish()` passes skbs through l3mdev receive handling, calls the core finish path, and then calls `dst_input()` unless dropped.
- `ip_local_deliver()` defragments local-delivery fragments with `IP_DEFRAG_LOCAL_DELIVER`, then invokes `NF_INET_LOCAL_IN` before `ip_local_deliver_finish()`.
- `ip_local_deliver_finish()` orphans received frags if needed, clears delivery time, pulls the IP header, and calls `ip_protocol_deliver_rcu()`.
- `ip_protocol_deliver_rcu()` first delivers to raw sockets, then dispatches to the registered protocol handler in `inet_protos[]`; negative handler returns resubmit to another protocol. Unknown protocols send ICMP Protocol Unreachable unless a raw socket consumed a copy.
- `ip_list_rcv()` batches packets by device/net, applies core validation and pre-routing hooks to lists, then batches final `dst_input()` by route while using route hints when safe.

## Dependencies

- Depends on netfilter IPv4 hooks, route input and route hints, XFRM policy checks, raw socket delivery, protocol handler registry (`inet_protos`), TCP/UDP early demux, fragment reassembly, IP options compilation/source-route processing, l3mdev, multicast routing headers, ICMP generation, and IPv4 statistics.
- Uses RCU around protocol delivery and route/inet device access.

## Integration Points

- Link-layer packet_type dispatch calls `ip_rcv()` or `ip_list_rcv()`.
- Routing returns `dst_input()` targets such as local delivery or forwarding; local delivery returns here through `ip_local_deliver()`.
- `ip_forward.c` uses `ip_call_ra_chain()` for Router Alert handling on forwarded packets.
- `ip_options.c` supplies compile and received source-route processing.
- TCP and UDP integrate through early demux and registered protocol handlers.

## Risks

- Header validation and trimming must happen before transport access; otherwise malformed or padded frames can confuse protocol handlers.
- Early demux stores a referenced socket in `skb->sk` with destructor `sock_edemux`; tuple revalidation and dst cache checks must remain correct.
- IP options can mutate the header, reroute source-routed packets, or emit ICMP parameter problems; skb copy-on-write is required before mutation.
- Batched receive route hints must only be used when custom rules, local broadcast/zeronet, and multipath flags do not invalidate the hint.
- Raw delivery and protocol delivery ownership is subtle: raw sockets may clone, protocol handlers consume, and unknown protocol paths must not double-free.

## Test/Build Signals

- Runtime validation includes malformed header drops, checksum failures, padded frame trimming, netfilter pre-routing/local-in behavior, local fragment defrag, Router Alert delivery, raw socket delivery, unknown protocol ICMP, TCP/UDP early demux, source-route handling, l3mdev receive, and batched GRO/list receive.
- Useful counters are `IPSTATS_MIB_IN`, `INHDRERRORS`, `CSUMERRORS`, `INDISCARDS`, `INDELIVERS`, `INUNKNOWNPROTOS`, multicast/broadcast input stats, and `LINUX_MIB_IPRPFILTER`.
- Build coverage should include TCP, UDP, raw sockets, netfilter IPv4, XFRM, l3mdev, multicast routing, and route classid when available.
