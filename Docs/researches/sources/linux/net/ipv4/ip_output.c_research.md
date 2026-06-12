# Research: sources/linux/net/ipv4/ip_output.c

## Purpose
`ip_output.c` implements IPv4 transmit assembly and egress delivery. It builds IPv4 headers, sends locally generated packets through netfilter and routing output, handles multicast/broadcast loopback, fragments oversized datagrams, corks multi-part socket writes, and turns queued socket data into final `sk_buff` packets.

## Important APIs and Data Structures
- Output entry points: `ip_local_out()`, `__ip_local_out()`, `ip_output()`, `ip_mc_output()`, `ip_queue_xmit()`, `__ip_queue_xmit()`, `ip_build_and_send_pkt()`, `ip_send_skb()`, `ip_push_pending_frames()`, and `ip_send_unicast_reply()`.
- Fragment helpers: `ip_do_fragment()`, `ip_fragment()`, `ip_fraglist_init()`, `ip_fraglist_prepare()`, `ip_frag_init()`, `ip_frag_next()`, and `ip_generic_getfrag()`.
- Corking helpers: `ip_append_data()`, `__ip_append_data()`, `ip_make_skb()`, `__ip_make_skb()`, `ip_flush_pending_frames()`, and the internal `ip_setup_cork()` / `ip_cork_release()` pair.
- Core data structures include `struct sk_buff`, `struct iphdr`, `struct rtable`, `struct flowi4`, `struct inet_sock`, `struct inet_cork`, `struct ipcm_cookie`, `struct ip_frag_state`, and `struct ip_fraglist_iter`.

## Control Flow
Header generation begins in paths such as `ip_build_and_send_pkt()` and `__ip_queue_xmit()`: route state is resolved or reused, IP options are applied, TTL/TOS/DF/IPID fields are chosen, socket priority and mark are copied, and the packet is handed to `ip_local_out()`. `__ip_local_out()` updates output counters, fixes total length and checksum, lets L3 master devices redirect if needed, and invokes the `NF_INET_LOCAL_OUT` hook before destination output.

The final egress path is `ip_output()` or `ip_mc_output()` into `NF_INET_POST_ROUTING`, then `ip_finish_output()`. That path runs cgroup BPF egress programs, handles XFRM reroute after NAT, tests GSO and MTU, fragments if needed, and finally calls `ip_finish_output2()` to run lightweight tunnel output and neighbor resolution.

Fragmentation has a fast path for valid `frag_list` skb layouts and a copying slow path. Both set per-fragment IPv4 headers, preserve metadata, update checksums, and account `IPSTATS_MIB_FRAG*` counters.

Socket corking stores data on `sk_write_queue` through `ip_append_data()`, with support for checksum offload, page frags, splice pages, zerocopy, timestamps, GSO sizing, and PMTU checks. `__ip_make_skb()` coalesces queued fragments into one datagram, builds the IPv4 header, attaches the route from the cork, then `ip_send_skb()` sends it.

## Dependencies
This file depends on routing (`route.h`, `rtable`, `dst_output`), IPv4 options and identification, netfilter IPv4 hooks, XFRM policy/output, cgroup BPF egress, neighbor/ARP output, lightweight tunnels, multicast IGMP state, socket corking and memory accounting, checksum/GSO helpers, ICMP error generation, and per-net IPv4 statistics.

## Integration Points
- Transport protocols use `ip_queue_xmit()` and corking APIs to emit TCP, UDP, raw, and reply packets.
- Netfilter observes both local-out and post-routing stages.
- XFRM, lightweight tunnels, and L3 master devices can reroute or transform packets before final device output.
- ICMP and PMTU feedback is generated from fragmentation failures and cork size checks through `icmp_send()` and `ip_local_error()`.
- `ip_init()` initializes route state, inet peers, and multicast support at IPv4 stack startup.

## Risks
- MTU/DF handling is subtle: `ignore_df`, `IPSKB_FRAG_PMTU`, GSO, cork `fragsize`, and destination MTU all influence whether a packet is fragmented or rejected.
- Fragmentation must preserve skb metadata, options, timestamps, ownership, and statistics while avoiding cloned/shared skb hazards.
- Corking mixes socket memory accounting, zerocopy references, splice pages, checksum mode changes, and timestamp keys; error unwinding must release partially queued state.
- Netfilter/XFRM reroute can re-enter output with changed destination state.
- Neighbor lookup or headroom expansion failures drop packets late in the path.

## Test/Build Signals
- Build coverage should include `CONFIG_NETFILTER`, `CONFIG_XFRM`, `CONFIG_IP_MULTICAST`, cgroup BPF, GSO, and IP options.
- Runtime signals include successful TCP/UDP/raw IPv4 transmit, multicast/broadcast loopback, PMTU `EMSGSIZE` error queue behavior, DF and non-DF fragmentation, GSO segmentation over small MTUs, zerocopy/splice sends, and ICMP reply generation.
- Useful counters are `IPSTATS_MIB_OUT*`, `OUTNOROUTES`, `OUTDISCARDS`, and `FRAGOKS/FRAGFAILS/FRAGCREATES`.
