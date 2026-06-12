# Research: sources/linux/net/netfilter/ipvs/ip_vs_proto_tcp.c

## Purpose

`ip_vs_proto_tcp.c` implements IPVS protocol support for TCP. It schedules new TCP connections, rewrites TCP ports and checksums for NAT forwarding, manages TCP connection state transitions and timeouts, and binds TCP application helpers.

## Important APIs/Data Structures

- `tcp_conn_schedule()` detects schedulable new TCP traffic and calls `ip_vs_schedule()`.
- `tcp_snat_handler()` and `tcp_dnat_handler()` rewrite source or destination ports and update checksums.
- `tcp_csum_check()`, `tcp_fast_csum_update()`, and `tcp_partial_csum_update()` handle checksum validation and adjustment.
- `tcp_timeouts`, `tcp_state_name_table`, and `tcp_state_active_table` define timeout and active/inactive semantics.
- `struct tcp_states_t`, `tcp_states`, and `tcp_states_dos` encode normal and secure-TCP state transitions.
- `tcp_register_app()`, `tcp_unregister_app()`, and `tcp_app_conn_bind()` manage TCP IPVS application helpers.
- `ip_vs_protocol_tcp` publishes the protocol handler.

## Control Flow

The scheduling hook reads the TCP header unless handling an ICMP-embedded packet. It only schedules SYN traffic unless sloppy TCP is enabled, and rejects RST or malformed packets. It finds a matching service by virtual endpoint, drops if IPVS is overloaded, and asks the IPVS scheduler to create a connection.

SNAT and DNAT handlers ensure the TCP header is writable, optionally validate checksums and call IPVS application helpers, then rewrite the TCP source or destination port. Depending on skb checksum mode and whether payload was rewritten, they either update checksums incrementally, adjust partial checksums, or recompute the full TCP checksum.

State transition reads the TCP flags, maps them through the current state table, updates active/inactive destination counters when the state crosses active boundaries, assures control connections when established, and refreshes the connection timeout.

## Dependencies

- Uses IPv4/IPv6 checksum helpers, TCP header definitions, skb writable/header APIs, and indirect-call annotations.
- Depends on IPVS service lookup, scheduling, app helper callbacks, connection flags, destination counters, and per-netns protocol data.
- Secure TCP behavior is toggled through `timeout_change()` by switching the state table.

## Integration Points

- `ip_vs_proto.c` registers `ip_vs_protocol_tcp` globally and allocates per-netns timeout/app data.
- TCP application helpers attach only to NAT connections matching the virtual port.
- IPVS packet paths call SNAT/DNAT handlers for masquerading and call `state_transition` as packets pass through.

## Risks

- Incorrect checksum-mode handling can corrupt packets, especially when application helpers rewrite payload.
- The state machine must stay aligned with IPVS connection accounting because active/inactive counters are updated here.
- Sloppy TCP and secure TCP modes change scheduling and transition behavior, so sysctl combinations need coverage.
- IPv6 fragments bypass rewriting because the TCP header may not be available.

## Test/Build Signals

- Builds when `CONFIG_IP_VS_PROTO_TCP` is enabled.
- Tests should cover SYN scheduling, sloppy TCP behavior, NAT rewrite checksum modes, application helper binding, state transitions, and active/inactive counter updates.
- Debug output reports TCP state transitions, helper binding, checksum failures, and packet rewrite details.
