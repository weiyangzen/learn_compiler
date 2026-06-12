# Research: sources/linux/net/netfilter/ipvs/ip_vs_proto_udp.c

## Purpose

`ip_vs_proto_udp.c` implements IPVS protocol support for UDP. It schedules UDP flows, performs UDP port rewriting and checksum updates for NAT, maintains UDP timeouts, and binds UDP application helpers.

## Important APIs/Data Structures

- `udp_conn_schedule()` locates services and schedules UDP connections.
- `udp_snat_handler()` and `udp_dnat_handler()` rewrite UDP source or destination ports.
- `udp_csum_check()`, `udp_fast_csum_update()`, and `udp_partial_csum_update()` validate and adjust UDP checksums.
- `udp_timeouts` and `udp_state_name_table` define the single UDP state and timeout.
- `udp_register_app()`, `udp_unregister_app()`, and `udp_app_conn_bind()` manage UDP app helpers.
- `ip_vs_protocol_udp` publishes the protocol handler.

## Control Flow

The scheduling hook obtains UDP ports from the packet or from the embedded transport header in ICMP handling. It finds a matching service by destination or inverse source endpoint, checks global drop pressure, and calls `ip_vs_schedule()`. If scheduling returns no connection, it either invokes `ip_vs_leave()` or drops depending on the scheduler's ignored result.

NAT handlers ensure the UDP header is writable, optionally call application helpers, rewrite the relevant port, and update checksums. If a UDP checksum is zero and no payload checksum is needed, the handler can avoid incremental checksum work; otherwise full recomputation uses IPv4 or IPv6 pseudo-header helpers and maps zero to `CSUM_MANGLED_0`.

State transition refreshes the UDP timeout and assures the control connection on output packets.

## Dependencies

- Uses UDP, IPv4, IPv6 checksum, skb, and netfilter primitives.
- Depends on IPVS service lookup, scheduling, app helpers, protocol data, and connection assurance.
- Uses per-netns UDP app hash tables and timeout tables initialized by `__udp_init()`.

## Integration Points

- Registered by `ip_vs_proto.c` when UDP protocol support is enabled.
- UDP IPVS app helpers are indexed by virtual port and attached only for NAT connections.
- SIP persistence uses UDP packets but lives in the separate persistence engine file.

## Risks

- UDP has limited connection semantics, so timeout refresh and scheduling decisions may not reflect application sessions.
- Zero UDP checksums, partial checksums, and payload-mangling paths need careful coverage.
- IPv6 fragments skip NAT header rewrite if the transport header is not available.

## Test/Build Signals

- Builds when `CONFIG_IP_VS_PROTO_UDP` is enabled.
- Tests should cover normal scheduling, ICMP-related port extraction, NAT checksum handling for zero/nonzero checksums, app helper binding, and timeout refresh.
- Debug output reports helper binding, checksum failures, and rewrite checksum calculations.
