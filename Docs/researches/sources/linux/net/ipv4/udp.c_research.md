# Research: sources/linux/net/ipv4/udp.c

## Purpose
This file implements the IPv4 UDP transport core: bind-time port allocation, UDP socket hash tables, lookup/demultiplexing, ICMP error handling, send and receive paths, socket options, procfs/BPF iteration, per-network-namespace UDP table setup, and protocol registration through `udp_prot`.

## Important APIs/data structures
- Global state includes `udp_table`, `sysctl_udp_mem`, `udp_memory_per_cpu_fw_alloc`, `udp_encap_needed_key`, and optional `udpv6_encap_needed_key`.
- Main exported APIs include `__udp4_lib_lookup`, `udp4_lib_lookup`, `udp_encap_enable`, `udp_encap_disable`, `udp4_hwcsum`, `udp_set_csum`, `udp_sendmsg`, `__skb_recv_udp`, `__udp_disconnect`, `udp_prot`, and `udp_flow_hashrnd`.
- Important socket/table objects are `struct udp_table`, primary `hash`, secondary `hash2`, optional four-tuple `hash4`, `struct udp_sock`, `struct udp_hslot`, `reader_queue`, and per-NUMA `udp_prod_queue`.
- `udp_prot` wires UDP into the socket layer with callbacks for `connect`, `disconnect`, `get_port`, `hash`, `unhash`, `rehash`, `sendmsg`, `recvmsg`, options, destruction, and BPF psock replacement.

## Control flow
Binding enters `udp_v4_get_port`, precomputes address hashes, and delegates to `udp_lib_get_port`. Explicit ports scan conflict rules, reuse/reuseport compatibility, device binding, and local address equality. Ephemeral binds randomize the first candidate and stride through the range while using a bitmap for occupied ports in a hash chain.

Receive starts in `udp_rcv`: it validates the UDP header and length, trims padding, initializes checksum state, tries early stolen socket lookup, handles multicast/broadcast fanout, falls back to `__udp4_lib_lookup_skb`, or sends ICMP port unreachable on no socket. `udp_queue_rcv_one_skb` applies XFRM policy, optional UDP encapsulation callbacks, BPF/classic socket filters, pktinfo preparation, and enqueue scheduling. `__udp_enqueue_schedule_skb` batches per-NUMA lockless producer queues into `sk_receive_queue`, enforces receive memory, and wakes readers. `udp_recvmsg` pulls from `reader_queue`, validates/copies checksums, fills source address and ancillary data, and consumes or peeks the skb.

Send starts in `udp_sendmsg`: it validates destination and flags, parses UDP/IP control messages, runs cgroup BPF send hooks, resolves routing, handles corking, and builds an skb through `ip_make_skb` or `ip_append_data`. `udp_send_skb` fills the UDP header, handles UDP GSO, computes or prepares checksums, and calls `ip_send_skb`.

## Dependencies
The file depends on core socket, IPv4 route/output, checksum, XFRM, netfilter, cgroup BPF, reuseport, procfs/seq_file, RPS/busy-poll, GRO/GSO, UDP tunnel, and namespace support. IPv6 hooks are conditional for dual-stack sockets and encapsulation.

## Integration points
It integrates with IP via `ip_send_skb`, `ip_route_output_flow`, `ip_recv_error`, `ip_cmsg_recv_offset`, and ICMP error delivery. It integrates with XFRM through inbound policy checks and ESP-in-UDP socket option setup. UDP tunnels use encapsulation callbacks and GRO registration. `/proc/net/udp` and BPF iterators expose socket tables. Net namespaces get per-net UDP sysctls and optionally private hash tables.

## Risks
The highest-risk areas are hash table locking and RCU lifetime, reuseport selection, checksum deferral, UDP GSO/GRO interactions, encapsulation resubmission return codes, receive memory accounting, and races around address rehashing. The fallback primary-hash lookup exists specifically to cover receive lookup racing with address changes before secondary/four-tuple rehash completes.

## Test/build signals
Build coverage is controlled by `CONFIG_PROC_FS`, `CONFIG_BPF_SYSCALL`, `CONFIG_IPV6`, `CONFIG_XFRM`, `CONFIG_NET_UDP_TUNNEL`, and netfilter options. Useful runtime signals are UDP MIB counters for `INDATAGRAMS`, `INERRORS`, `CSUMERRORS`, `RCVBUFERRORS`, `MEMERRORS`, `NOPORTS`, and `SNDBUFERRORS`, `/proc/net/udp` output, BPF UDP iterators, UDP socket option behavior, and tunnel/GRO tests that exercise encapsulated receive paths.
