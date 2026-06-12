# Research: sources/linux/net/sctp/protocol.c

## Purpose

`protocol.c` is the central SCTP module initialization, IPv4 address-family implementation, per-network-namespace default setup, local-address tracking, UDP-encapsulation socket management, and IPv4 socket/protocol registration file.

## Important APIs/Data Structures

- Global SCTP state includes `sctp_globals`, `sctp_assocs_id`, AF/PF function pointers, kmem caches, and sysctl memory defaults.
- IPv4 AF/PF implementations are `sctp_af_inet` and `sctp_pf_inet`.
- Address utilities include IPv4 sockaddr conversion, address-parameter conversion, wildcard checks, binding availability, scope calculation, dst/source route lookup, ECN marking, and seq-file dumping.
- Local address tracking uses `net->sctp.local_addr_list`, `sctp_get_local_addr_list()`, `sctp_inetaddr_event()`, and `sctp_free_local_addr_list()`.
- Auto-ASCONF address change queueing uses `sctp_addr_wq_mgmt()`, `sctp_addr_wq_timeout_handler()`, and `sctp_free_addr_wq()`.
- UDP encapsulation uses `sctp_udp_sock_start()`, `sctp_udp_sock_stop()`, and `sctp_udp_rcv()`.
- Registration helpers include `sctp_register_af()`, `sctp_get_af_specific()`, `sctp_register_pf()`, and `sctp_get_pf_specific()`.
- Module lifecycle is managed by `sctp_init()` and `sctp_exit()`.

## Control Flow

`sctp_init()` allocates caches and counters, initializes stream defaults and association IDs, sizes SCTP memory sysctls, allocates endpoint and bind hash tables, initializes the transport rhashtable, registers global sysctls, registers IPv4/IPv6 AF/PF hooks, initializes stream schedulers, registers per-net defaults, registers IPv4/IPv6 protosw entries, creates per-net control sockets, registers IPv4/IPv6 packet protocols, and finally initializes offload support.

Per-net `sctp_defaults_init()` sets RFC-style default timers, retransmission limits, feature toggles, buffer policies, UDP encapsulation defaults, scope policy, L3 master behavior, sysctls, per-CPU MIBs, procfs, debug object counters, local address lists, and auto-ASCONF queues/timers. `sctp_ctrlsock_init()` separately creates the control endpoint socket used for OOTB processing.

IPv4 transmit flow uses `sctp_v4_get_dst()` to resolve a route and validate source addresses against the bind list, `sctp_v4_get_saddr()` to cache the selected source, and `sctp_v4_xmit()` to send native SCTP through `__ip_queue_xmit()` or UDP-encapsulated SCTP through `udp_tunnel_xmit_skb()`.

## Dependencies

The file depends on Linux module, netdevice, IPv4 route/address notifier, socket, proc/sysctl, UDP tunnel, dst, ECN, RCU, and memory allocation APIs. It also calls into IPv6 SCTP support, offload initialization, proc setup, sysctl setup, stream scheduler initialization, transport hash initialization, and common receive/error helpers.

## Integration Points

- Provides the IPv4 `struct net_protocol` handler that calls `sctp_rcv()` and `sctp_v4_err()`.
- Registers socket operations for PF_INET `SOCK_SEQPACKET` and `SOCK_STREAM`.
- Supplies IPv4 AF hooks used by receive lookup, output packet transmission, proc address printing, bind/connect validation, and association address parameter generation.
- Initializes procfs via `proc.c`, object counters via `objcnt.c`, offload via `offload.c`, and IPv6 support via `ipv6.c`.
- Creates `net->sctp.ctl_sock`, used by `input.c` endpoint fallback for OOTB packets.

## Risks

Initialization and cleanup ordering are critical. Failure paths must unwind only resources already registered, and teardown must unregister packet handlers before destroying protocol/socket state. IPv4 route/source validation is subtle for bound devices, nonlocal bind, and source address changes. Address notifier and auto-ASCONF queue handling uses RCU plus spin locks and can race with namespace teardown or mass address changes. UDP encapsulation sockets must be started/stopped consistently when sysctl state changes elsewhere.

## Test/Build Signals

Build signals include successful SCTP module build with IPv4, optional IPv6, procfs, sysctl, and offload support. Runtime checks include module load/unload, creation of SCTP sockets, `/proc/net/sctp` setup per namespace, IPv4 bind/connect/send/receive, source address changes triggering local list updates, UDP encapsulation receive, and sysctl default visibility. Failure-path testing should exercise registration failures where possible through fault injection.
