# Research: sources/linux/net/ipv4/af_inet.c

## Purpose
This file implements the PF_INET socket family and core IPv4 stack initialization. It creates IPv4 sockets, dispatches generic socket operations to TCP/UDP/raw/ping protocols, registers base protocols and packet handlers, initializes IPv4 per-network defaults and MIBs, and wires GSO/GRO offload handling.

## Important APIs and Data Structures
- `inet_family_ops` points PF_INET socket creation at `inet_create()`.
- `inetsw[]` and `inetsw_array[]` map socket types/protocols to `struct inet_protosw` entries for TCP, UDP, ICMP ping, and raw sockets.
- `inet_stream_ops`, `inet_dgram_ops`, and `inet_sockraw_ops` implement the user-facing socket operation tables.
- Exported socket helpers include `inet_release()`, `inet_bind()`, `__inet_bind()`, `inet_dgram_connect()`, `inet_stream_connect()`, `__inet_stream_connect()`, `inet_accept()`, `inet_getname()`, `inet_sendmsg()`, `inet_recvmsg()`, `inet_shutdown()`, and `inet_ioctl()`.
- Offload helpers include `inet_gso_segment()`, `inet_gro_receive()`, `inet_gro_complete()`, and IP-in-IP variants.
- Initialization functions include `inet_init()`, `ipv4_offload_init()`, `init_ipv4_mibs()`, and `init_inet_pernet_ops()`.

## Control Flow
`inet_create()` validates the requested protocol, searches `inetsw[sock->type]`, optionally requests a protocol module, enforces `CAP_NET_RAW` for raw sockets, allocates the protocol-specific sock, applies defaults, hashes protocol-number sockets, and runs protocol init plus cgroup BPF hooks. Bind flows through protocol-specific bind if present, otherwise BPF bind hooks and `__inet_bind()`, which validates local/nonlocal addresses, privileged ports, socket state, port allocation, post-bind BPF hooks, and address/port locks.

Datagram connect handles `AF_UNSPEC` disconnect, optional BPF pre-connect, autobind, and protocol connect. Stream connect drives TCP-like state transitions, handles nonblocking and blocking waits, deferred connect, disconnect, and socket state updates. Send/receive prepare or dispatch through the current protocol, accounting for `IPV6_ADDRFORM` races by reading `sk_prot` with `READ_ONCE()`.

`inet_init()` registers TCP/UDP/raw/ping protos, registers PF_INET, adds ICMP/UDP/TCP/IGMP network protocol handlers, registers default socket protocol switches, initializes ARP, IP, MIBs, TCP, UDP, raw, ping, ICMP, multicast routing, pernet defaults, proc entries, fragment handling, Ethernet IP packet receive, and tunnel core. `ipv4_offload_init()` separately registers UDP/TCP/IPIP offloads and the Ethernet IP packet offload callbacks.

## Dependencies
The file depends on core socket APIs, protocol implementations (`tcp_prot`, `udp_prot`, `raw_prot`, `ping_prot`), routing/FIB, ARP, ICMP, IGMP, XFRM, BPF cgroup hooks, GRO/GSO infrastructure, pernet operations, procfs helpers, and netdevice packet registration.

## Integration Points
This is the central integration point for IPv4 sockets and packet input. It dispatches ioctls to routing, ARP, and devinet code; exposes `inet_register_protosw()` and `inet_unregister_protosw()` for additional protocols; registers `ip_packet_type` for `ETH_P_IP`; and installs offload callbacks used by network devices and tunnel paths.

## Risks
Socket creation and bind paths are sensitive to locking, RCU, module autoloading, BPF hooks, namespace capabilities, and address/port hash consistency. Dynamic source-address reselection modifies socket identity after hashing and must coordinate with bind hash updates. Offload paths manipulate skb headers and must preserve checksums, IDs, and encapsulation metadata. The inspected snapshot includes obvious duplicated tokens/braces in several places, such as duplicated fast-open condition text, duplicated `else`, and an extra brace near `snmp_fold_field()`, which are high-confidence build-break signals for this source copy.

## Test and Build Signals
Core build signals include successful `fs_initcall(inet_init)` and `fs_initcall(ipv4_offload_init)` linkage with TCP/UDP/raw/ping/ARP/IP/ICMP. Runtime tests should cover IPv4 TCP/UDP/raw socket creation, bind/connect/listen/accept/send/recv/shutdown/ioctl, cgroup BPF bind/connect hooks, procfs entries, pernet initialization, GSO/GRO for TCP/UDP/IPIP, and packet receive registration. Compile testing this exact subset should flag the duplicated syntax artifacts if they are present in the checked source.
