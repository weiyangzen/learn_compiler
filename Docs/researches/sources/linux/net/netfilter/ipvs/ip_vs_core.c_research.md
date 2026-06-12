# Research: sources/linux/net/netfilter/ipvs/ip_vs_core.c

## Purpose
`ip_vs_core.c` is the central IPVS packet-path module. It initializes the IPVS subsystem, registers per-network-namespace state and netfilter hooks, normalizes IPv4/IPv6 packets into `struct ip_vs_iphdr`, looks up or schedules IPVS connections, applies NAT/ICMP rewriting, updates statistics and protocol state, and dispatches packets through the selected IPVS transmit method. It also provides generic helpers for the resizable hash-table abstraction shared by IPVS connection and service tables.

## Important APIs and Data Structures
- `ip_vs_proto_name()`, `ip_vs_checksum_complete()`, `ip_vs_nat_icmp()`, and `ip_vs_nat_icmp_v6()` provide exported protocol naming, checksum, and ICMP NAT helpers used by IPVS protocol and transmit code.
- `ip_vs_rht_alloc()`, `ip_vs_rht_free()`, `ip_vs_rht_rcu_free()`, `ip_vs_rht_desired_size()`, `ip_vs_rht_set_thresholds()`, and `ip_vs_rht_hash_linfo()` implement generic RCU-friendly resizable hash-table allocation, threshold sizing, and local-info hashing.
- `ip_vs_schedule()` and `ip_vs_sched_persist()` select a real server for new connections, create `struct ip_vs_conn` entries, create persistence templates when needed, and update service/destination connection counters.
- `ip_vs_leave()` handles the no-destination case: cache-bypass connection creation, FTP pass-through exceptions, ICMP unreachable generation, or packet drop.
- `ip_vs_new_conn_out()` and `__ip_vs_rs_conn_out()` support real-server-initiated UDP flows through persistence engines that implement `conn_out`.
- `ip_vs_in_hook()`, `ip_vs_out_hook()`, and `ip_vs_forward_icmp()` are the netfilter hook entry points for incoming requests, outgoing replies, locally generated traffic, forwarded traffic, and ICMP error handling.
- `ip_vs_ops4` and, when IPv6 is enabled, `ip_vs_ops6` describe the hook priorities for `LOCAL_IN`, `LOCAL_OUT`, and `FORWARD`.
- `ipvs_core_ops` allocates namespace-local `struct netns_ipvs`; `ipvs_core_dev_ops` handles device-phase namespace cleanup.

## Control Flow
Module initialization calls `ip_vs_control_init()`, initializes protocol support and connection tables, registers pernet operations, then registers the legacy ioctl and generic netlink control interfaces. Per-namespace initialization wires together estimator, control, protocol, application, connection, and sync subsystems before enabling packet handling once services are later configured.

Inbound packet flow starts in `ip_vs_in_hook()`. The hook skips packets already marked by IPVS, non-host packets, disabled backup-only namespaces, and unsupported protocols. ICMP and ICMPv6 are routed through dedicated error handlers. For supported transport protocols, IPVS first searches for an existing connection through the protocol's `conn_in_get` callback. New SYN or SCTP INIT packets may trigger connection reuse or rescheduling when old entries are reusable or point at unavailable destinations. If no connection exists, `ip_vs_try_to_schedule()` delegates to the protocol `conn_schedule` callback, which eventually reaches `ip_vs_schedule()`. The chosen connection updates input stats and state, then its `packet_xmit` callback transmits or forwards the packet.

Outbound flow starts in `ip_vs_out_hook()`. It handles related ICMP errors first, obtains protocol data, optionally defragments IPv4, then looks up an existing outgoing connection via `conn_out_get`. Matching NAT connections pass through `handle_response()`, which rewrites source address/ports through protocol SNAT callbacks, reroutes if configured, updates output stats and conntrack, and returns `NF_ACCEPT`. If no connection exists, UDP packets from known real services can create an outbound connection via a persistence engine, and NAT ICMP notification may be sent to real servers for unmatched traffic.

ICMP handling is split by direction. `ip_vs_out_icmp()` and `ip_vs_out_icmp_v6()` detect error packets related to IPVS replies and use `handle_response_icmp()` to rewrite embedded headers for NATed flows. `ip_vs_in_icmp()` and `ip_vs_in_icmp_v6()` map client-side ICMP errors to existing or newly scheduled connections, including special IPv4 handling for IPIP, GUE/UDP, and GRE tunnel PMTU errors.

## Dependencies
This file depends on Linux netfilter hook infrastructure, IPv4/IPv6 routing and defragmentation, TCP/UDP/SCTP/ICMP headers, GUE and GRE tunnel headers, net namespace generic storage, RCU, per-cpu statistics, protocol modules through `struct ip_vs_protocol` and `struct ip_vs_proto_data`, connection APIs, scheduler APIs, persistence engines, application helpers, sync daemon code, conntrack helpers, and the IPVS control subsystem.

## Integration Points
`ip_vs_core.c` is the runtime junction for services configured by `ip_vs_ctl.c`, connections managed by `ip_vs_conn.c`, protocol modules, scheduler modules such as `ip_vs_dh.c` and `ip_vs_fo.c`, the FTP helper in `ip_vs_ftp.c`, estimators in `ip_vs_est.c`, and transmit routines in `ip_vs_xmit.c`. It registers hooks only when services exist, and it respects namespace-local sysctl settings such as `backup_only`, `cache_bypass`, `conn_reuse_mode`, `expire_nodest_conn`, `nat_icmp_send`, `schedule_icmp`, `snat_reroute`, and `ignore_tunneled`.

## Risks
The packet path mixes RCU lookups, connection refcounts, packet ownership transfer, netfilter verdicts, route recomputation, and optional conntrack state; incorrect return paths can leak references, double-touch freed skbs, or bypass conntrack updates. Persistent scheduling must free `pe_data` on every failure path and must keep connection templates consistent with destination availability. ICMP and tunnel error parsing depends on embedded headers being present and writable. IPv4 fragmentation and IPv6 fragment handling differ. Hook priority changes can affect firewall visibility and NAT ordering. The resizable hash-table helpers rely on table IDs, seqcounts, and RCU readers observing at most two linked tables.

## Test and Build Signals
Build signals include `CONFIG_IP_VS_IPV6`, `CONFIG_SYSCTL`, `CONFIG_IP_VS_PROTO_TCP`, `CONFIG_IP_VS_PROTO_UDP`, `CONFIG_IP_VS_PROTO_SCTP`, and optional conntrack. Runtime coverage should add, edit, and delete services; exercise NAT, direct-routing, tunnel, local-node, fwmark, persistent, one-packet UDP, and FTP-related services; verify IPv4 and IPv6 netfilter hook registration/unregistration; send inbound requests, outbound replies, ICMP/ICMPv6 errors, fragmented IPv4 packets, and tunnel PMTU errors; and confirm estimator, sync, conntrack, and per-cpu stats move as expected.
