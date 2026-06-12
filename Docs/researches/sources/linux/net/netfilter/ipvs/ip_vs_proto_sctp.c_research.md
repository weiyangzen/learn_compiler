# Research: sources/linux/net/netfilter/ipvs/ip_vs_proto_sctp.c

## Purpose

`ip_vs_proto_sctp.c` implements IPVS protocol support for SCTP. It schedules SCTP associations, rewrites SCTP ports for NAT, validates and recomputes SCTP CRC checksums, tracks SCTP association states, and binds SCTP application helpers.

## Important APIs/Data Structures

- `sctp_conn_schedule()` schedules INIT or sloppy SCTP traffic.
- `sctp_snat_handler()` and `sctp_dnat_handler()` rewrite SCTP ports and recompute CRCs when needed.
- `sctp_csum_check()` validates SCTP CRC32c via `sctp_compute_cksum()`.
- `enum ipvs_sctp_event_t` and `sctp_events[]` map chunk types to state-machine events.
- `sctp_states` is a direction/event/state transition table.
- `sctp_timeouts` and `sctp_state_name_table` define timeout and display behavior.
- `sctp_register_app()`, `sctp_unregister_app()`, and `sctp_app_conn_bind()` manage app helpers.
- `ip_vs_protocol_sctp` publishes the protocol handler.

## Control Flow

The scheduling hook reads the SCTP common header and first chunk. It schedules INIT chunks unless sloppy SCTP mode permits other chunks, and rejects ABORT for new scheduling. It then finds the service and delegates to `ip_vs_schedule()`.

SNAT and DNAT handlers make the SCTP header writable, optionally invoke app helpers after checksum validation, rewrite source or destination ports, and recompute SCTP checksum unless GSO/offload handling allows deferral. State transition reads the first chunk, handles COOKIE_ECHO or COOKIE_ACK followed by bundled ABORT, maps the chunk to an event, applies input/output/input-only state tables, updates destination active/inactive counters around ESTABLISHED, and refreshes timeout.

## Dependencies

- Uses Linux SCTP headers and checksum support, IP/IPv6 helpers, skb APIs, and netfilter constants.
- Depends on IPVS connection flags, destination counters, service lookup, app helper hooks, and protocol data.
- Per-netns initialization creates SCTP app hash tables and timeout table copies.

## Integration Points

- Registered by `ip_vs_proto.c` when SCTP support is configured.
- IPVS NAT paths invoke the SCTP SNAT/DNAT handlers for masqueraded SCTP connections.
- App helper registration parallels TCP and UDP, indexed by virtual port.

## Risks

- SCTP chunk bundling rules make state detection more complex than TCP/UDP; only the relevant first or following ABORT chunk is inspected.
- Checksum recomputation must respect GSO and device SCTP CRC offload.
- The active/inactive accounting hinges on transition to and from `IP_VS_SCTP_S_ESTABLISHED`.
- Sloppy SCTP mode can schedule packets beyond INIT, changing acceptance behavior.

## Test/Build Signals

- Builds when `CONFIG_IP_VS_PROTO_SCTP` is enabled.
- Tests should cover INIT scheduling, sloppy mode, NAT port rewriting with CRC recomputation/offload, COOKIE/ABORT transition cases, and destination counter changes.
- Debug output reports SCTP state transitions and checksum failures.
