# Research: sources/linux/net/sctp/output.c

## Purpose

`output.c` implements SCTP packet assembly and transmission. It owns packet-level bundling decisions, DATA flow-control checks, AUTH/SACK/PAD insertion, SCTP header construction, checksum/GSO preparation, and dispatch through the address-family-specific transmit hook.

## Important APIs/Data Structures

- `struct sctp_packet` is the packet assembly state: transport, ports, verification tag, chunk list, size/overhead, PMTU/GSO limits, and flags for COOKIE-ECHO, SACK, DATA, AUTH, and IP fragmentation.
- `sctp_packet_init()`, `sctp_packet_config()`, `sctp_packet_reset()`, and `sctp_packet_free()` manage packet lifecycle.
- `sctp_packet_append_chunk()` is the public bundling API. It checks DATA eligibility, optionally bundles AUTH and SACK chunks, appends the requested chunk, and may bundle PAD for PLPMTUD probes.
- `sctp_packet_transmit_chunk()` appends or flushes a packet when PMTU limits are reached.
- `sctp_packet_transmit()` builds the head skb, writes the SCTP common header, packs chunks, starts autoclose timers, updates stats, and calls `tp->af_specific->sctp_xmit()`.
- `sctp_packet_pack()` merges chunk skbs, calculates HMAC for AUTH, handles GSO frag-list assembly, and sets SCTP CRC or checksum-offload metadata.

## Control Flow

`sctp_packet_config()` prepares the packet for a transport flush. It updates path MTU/dst state when needed, syncs association PMTU, prepends ECNE if appropriate, and sets `max_size` from GSO capability or association PMTU.

When a chunk is appended, DATA chunks first pass receiver-window, congestion-window, Nagle, and delay checks in `sctp_packet_can_append_data()`. The append path then tries to add AUTH when required, bundle a pending SACK when sending DATA, enforce fit rules in `sctp_packet_will_fit()`, and finally records packet state. DATA append also updates flight-size/outstanding-byte accounting, peer rwnd, TSN assignment, stream sequence numbering, send timestamps, and retransmission counters.

Transmit allocates a head skb sized for either a single packet or GSO cover packet, pushes the SCTP header, validates dst availability, and packs the chunk list. If GSO is used, chunk data becomes frag-list packets and the head skb gets `gso_size = GSO_BY_FRAGS`; otherwise chunks merge into one skb and get software or hardware SCTP CRC setup. Transmission is delegated to IPv4 or IPv6 AF hooks.

## Dependencies

This file depends on SCTP core, state-machine chunk constructors, SCTP auth/checksum helpers, socket/skb/dst APIs, ECN support, and transport/association fields maintained by `protocol.c`, `ipv6.c`, and `outqueue.c`.

## Integration Points

- `outqueue.c` uses packet APIs for normal control/data flushes and retransmission.
- IPv4 and IPv6 transmit hooks come from `sctp_af_inet` and `sctp_af_inet6`.
- SACK and AUTH chunk creation integrates with state-machine/auth code.
- PMTU and route checks integrate with transport route management and ICMP handling from `input.c`.

## Risks

Packet sizing is the highest-risk area: PMTU, GSO maximum size, AUTH chunk overhead, PAD chunks, and congestion burst limits all interact. DATA accounting must remain consistent with SACK/retransmit paths or rwnd/flight-size bugs can occur. AUTH handling must ensure chunks with incompatible shared keys are not bundled. Checksum handling must match hardware capabilities and encapsulation state.

## Test/Build Signals

Useful signals include successful SCTP sends across small and large messages, AUTH-enabled associations, delayed SACK bundling, PLPMTUD probe padding, PMTU reduction retransmission, GSO-enabled large packets, UDP encapsulation, and valid `SctpOutSCTPPacks`, `SctpOutCtrlChunks`, ordered/unordered chunk counters, and per-association stats.
