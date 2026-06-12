# Research: sources/linux/net/ipv6/udp.c

## Purpose
Implements the IPv6 UDP protocol endpoint: socket lookup, receive delivery, ICMPv6 error handling, corked and uncorked send paths, UDP tunnel encapsulation hooks, early demux, procfs listing, and registration of the IPv6 UDP `inet6_protocol` and `inet_protosw`.

## Important APIs/Data Structures
- `udpv6_prot` is the protocol object for UDPv6 sockets, wiring close/connect/send/recv/options/hash callbacks into the generic socket layer.
- `udpv6_protosw` registers `SOCK_DGRAM` + `IPPROTO_UDP` with `inet6_dgram_ops`.
- `__udp6_lib_lookup()`, `udp6_lib_lookup_skb()`, and conditional `udp6_lib_lookup()` implement RCU socket lookup using IPv6 port/address hash tables, reuseport, connected-hash fallback, BPF socket lookup, device matching, and wildcard matching.
- `udpv6_rcv()`, `udpv6_queue_rcv_skb()`, and `udpv6_recvmsg()` are the receive-side packet and user-copy paths.
- `udpv6_sendmsg()`, `udp_v6_send_skb()`, `udp_v6_push_pending_frames()`, and `udp_v6_flush_pending_frames()` implement send, corking, GSO validation, checksum setup, and IPv4-mapped fallback to IPv4 UDP.
- `udpv6_encap_needed_key` gates UDP encapsulation/tunnel work, including `encap_rcv`, `encap_err_lookup`, and `encap_err_rcv`.
- `udp6_seq_ops` and `udp6_seq_afinfo` expose `/proc/net/udp6` when procfs is enabled.

## Control Flow
Initialization builds `net_hotdata.udpv6_protocol`, registers it with `inet6_add_protocol(IPPROTO_UDP)`, then registers the UDPv6 protosw. Receive flow validates the UDP header and length, initializes checksum state, tries early-demux socket ownership, handles multicast fanout, performs unicast lookup, applies zero-checksum policy, XFRM policy, netfilter connection tracking reset, ICMPv6 no-port generation, and queues accepted packets. Socket receive dequeues an skb, validates or completes checksum as needed, copies data and ancillary metadata, handles IPv4-mapped packets, and accounts drops or datagrams.

Send flow accepts IPv6, IPv4-mapped, or connected destinations; validates control messages, BPF cgroup send hooks, flow labels, scope IDs, multicast output interfaces, and routing; then either builds a one-shot skb with `ip6_make_skb()` or appends corked data with `ip6_append_data()`. `udp_v6_send_skb()` constructs the UDP header, rejects invalid GSO/no-check/XFRM combinations, computes software or hardware-assisted checksum metadata, and hands the skb to `ip6_send_skb()`.

## Dependencies
This file depends on IPv6 routing and datagram helpers, UDP core hash tables, socket reuseport, BPF cgroup hooks, XFRM policy, raw IPv6 delivery support, SEG6 destination extraction for ICMP errors, netfilter reset helpers, procfs/seq_file, busy-poll/RPS helpers, and UDP tunnel callbacks. It shares the UDP table through `net->ipv4.udp_table`.

## Integration Points
Registers the IPv6 UDP protocol handler and socket switch entry. Exports lookup helpers for netfilter/tproxy/socket modules and exports `udpv6_sendmsg()` and `udpv6_encap_enable()`. Calls into XFRM for inbound policy, tunnel error demultiplexing, and encapsulated receive hooks. Cooperates with GRO/offload code through shared lookup and static key state. Procfs integration creates per-net `udp6`.

## Risks
Socket lookup is highly concurrency-sensitive: RCU traversal, nulls-list restart, reuseport rescoring, BPF redirect, and address rehash fallback all need to remain consistent. Checksum behavior is security-sensitive because IPv6 normally rejects zero UDP checksums except for explicitly enabled tunnel sockets. GSO send forbids no-checksum and XFRM combinations; weakening those checks can emit invalid packets. The local snapshot contains duplicated statements such as repeated `if (need_rescore)`, repeated `SNMP_INC_STATS`, repeated `__wsum csum = 0`, and a duplicated `goto out_no_dst`, which are build or review risks in this source state.

## Test/Build Signals
Build coverage comes from IPv6 networking with UDP enabled, plus optional procfs, BPF, netfilter socket/tproxy, and tunnel configurations. Runtime signals include `/proc/net/udp6`, UDPv6 send/receive, IPv4-mapped UDP on dual-stack sockets, multicast fanout, PMTU ICMPv6 errors, UDP GSO, zero-checksum tunnel sockets, and teardown of encapsulation sockets.
