# Research: sources/linux/net/ipv6/tcp_ipv6.c

## Purpose

`tcp_ipv6.c` implements TCP over IPv6 protocol glue: connect, route and PMTU handling, ICMPv6 error processing, SYN/SYN-ACK/request socket handling, reset and ACK generation, MD5/TCP-AO integration, main receive demultiplexing, IPv4-mapped socket support, `/proc/net/tcp6`, protocol registration, and per-net control sockets.

## Important APIs/Data Structures

- `tcpv6_prot` is the `struct proto` for AF_INET6 TCP sockets, referencing connect, init, send/receive, memory accounting, hash, port, and teardown operations.
- `tcpv6_protosw` registers SOCK_STREAM/IPPROTO_TCP with `inet6_stream_ops`.
- `net_hotdata.tcpv6_protocol` registers `tcp_v6_rcv()` and `tcp_v6_err()` as the IPv6 protocol handlers for TCP.
- `ipv6_specific` and `ipv6_mapped` are `inet_connection_sock_af_ops` tables for native IPv6 and IPv4-mapped sockets.
- `tcp_sock_ipv6_specific` and `tcp_sock_ipv6_mapped_specific` provide MD5 and TCP-AO callbacks when configured.
- `tcp6_request_sock_ops` and `tcp_request_sock_ipv6_ops` define request socket allocation, ACK/reset sending, route lookup, SYN-ACK sending, syncookie generation, MD5, and AO hooks.
- `tcp_v6_connect()`, `tcp_v6_rcv()`, `tcp_v6_do_rcv()`, `tcp_v6_syn_recv_sock()`, `tcp_v6_send_response()`, and `tcp_v6_err()` are the central control paths.

## Control Flow

Connect starts in `tcp_v6_pre_connect()` for cgroup BPF address validation, then `tcp_v6_connect()` validates the sockaddr, handles flow labels, maps unspecified destinations to loopback, requires scope IDs for link-local destinations, and rejects multicast. IPv4-mapped destinations switch the socket to `ipv6_mapped` operations and call `tcp_v4_connect()`, rolling back on failure. Native IPv6 connect builds `flowi6`, applies IPv6 options, performs `ip6_dst_lookup_flow()`, chooses or updates the source address bind hash, stores the route, computes header length and MSS clamp, hashes the socket, initializes secure sequence and timestamp offsets, handles deferred Fast Open, and calls `tcp_connect()`.

ICMPv6 errors enter `tcp_v6_err()`, which looks up an established socket or request, handles TIME_WAIT and TCP-AO ignored ICMP accounting, converts ICMP errors to socket errors, validates sequence range and minimum hopcount, updates PMTU for Packet Too Big, applies redirects, reports fatal SYN errors, and stores hard or soft errors depending on state and ownership.

Listen and handshake handling uses `tcp_v6_conn_request()` for SYNs, `tcp_v6_init_req()` to populate IPv6 request addresses/options, `tcp_v6_route_req()` for request routing and security checks, `tcp_v6_send_synack()` to build and transmit SYN-ACKs, and `tcp_v6_syn_recv_sock()` to create children. Child creation clones IPv6 state, options, route, packet options, traffic class, MD5 keys, AO keys, inherited port state, and request ownership, while falling back to IPv4 child initialization for v4-mapped skbs.

Reset and ACK responses are built by `tcp_v6_send_response()`, which allocates a small skb, swaps ports and addresses, emits timestamp, MPTCP reset, MD5, or TCP-AO options as needed, sets the IPv6 pseudoheader checksum, chooses output interface, mark, priority, flowlabel, txhash, and route, then transmits with `ip6_xmit()`. `tcp_v6_send_reset()`, `tcp_v6_send_ack()`, `tcp_v6_timewait_ack()`, and `tcp_v6_reqsk_send_ack()` supply state-specific sequence, key, and option context.

Receive starts in `tcp_v6_rcv()`: it rejects non-host packets, validates TCP header length and checksum setup, looks up full, request, listener, or TIME_WAIT sockets, enforces XFRM policy, inbound MD5/AO hash checks, BPF/socket filters, minimum hopcount, and PSP policy, fills `TCP_SKB_CB`, and either calls `tcp_v6_do_rcv()` immediately under lock or queues backlog. `tcp_v6_do_rcv()` delegates IPv4 skbs to TCPv4, processes established fast path, handles listen syncookies via `cookie_v6_check()`, invokes state-machine processing, sends resets on drop reasons, and latches IPv6 packet options for userspace.

Initialization registers the IPv6 protocol handler, protosw, pernet TCPv6 control socket, and MPTCPv6 support. Procfs support creates `/proc/net/tcp6` and formats established, request, and TIME_WAIT sockets with IPv6 address fields.

## Dependencies

The file depends on IPv6 routing, flow labels, extension options, XFRM policy, ICMPv6 conversion, inet6 hash tables, TCP core state machine, request sockets, syncookies, MD5, TCP-AO, MPTCP, BPF cgroup/connect and socket filters, PSP policy helpers, procfs/seq_file, pernet control sockets, secure sequence generation, netfilter connection reset, and TCP/IPv6 SNMP stats.

## Integration Points

AF_INET6 stream sockets use `tcpv6_prot` and `tcpv6_protosw`. The IPv6 protocol table dispatches inbound TCP packets and ICMPv6 errors here. `syncookies.c` supplies cookie helpers through `tcp_request_sock_ipv6_ops`. `tcp_ao.c` supplies AO callbacks for full and request sockets. IPv4 TCP is reused for v4-mapped sockets through `ipv6_mapped` and child initialization. `/proc/net/tcp6` consumers use the seq operations defined here. Per-network namespaces receive a raw IPv6 TCP control socket for generated replies.

## Risks

This file is sensitive to socket lifetime and locking: established, request, listener, and TIME_WAIT paths use different reference rules. `IP6CB` is moved into `TCP_SKB_CB` and must be restored when packets are reprocessed. IPv4-mapped transitions must roll back `icsk_af_ops`, backlog handler, MPTCP state, and auth callbacks on connect failure. Reset/ACK authentication must avoid sending unauthenticated replies when MD5 or AO validation fails. PMTU errors must be sequence-validated to avoid spoofed MSS reductions. Child socket creation must free cloned options and route state on every failure path.

## Test/Build Signals

Build with combinations of `CONFIG_PROC_FS`, `CONFIG_SYN_COOKIES`, `CONFIG_TCP_MD5SIG`, `CONFIG_TCP_AO`, MPTCP, BPF, and PSP helpers. Runtime signals include native IPv6 connect/listen/accept, IPv4-mapped connect and accept, link-local scope handling, flowlabel reflection, ICMPv6 Packet Too Big and redirect processing, syncookie accept under listen overflow, MD5 and AO handshakes/resets/ACKs, TIME_WAIT ACK/RST behavior, XFRM policy drops, BPF connect/filter drops, `/proc/net/tcp6` output, and pernet init/exit cleanup.
