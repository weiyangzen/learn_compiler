# Research: sources/linux/net/sctp/input.c

## Purpose

`input.c` is the SCTP receive-side ingress and lookup layer. It accepts packets from the IPv4, IPv6, and UDP-encapsulation front ends, validates basic SCTP framing and CRC state, resolves the destination association or endpoint, and hands the resulting `sctp_chunk` into the endpoint/association inqueue or socket backlog. It also owns common ICMP error lookup/handling helpers and the hash tables used to find endpoints and transports.

## Important APIs/Data Structures

- `sctp_rcv()` is the main IP-layer receive entry point. It validates host delivery, minimum SCTP size, linearization/checksum state, address validity, XFRM policy, socket filters, and then chunkifies the skb.
- `sctp_backlog_rcv()` and `sctp_add_backlog()` preserve endpoint/association references while skbs wait on a socket backlog.
- `sctp_err_lookup()` and `sctp_err_finish()` are shared by IPv4 and IPv6 ICMP handlers. They validate SCTP verification tags before returning a locked socket plus held transport.
- `sctp_icmp_frag_needed()`, `sctp_icmp_redirect()`, and `sctp_icmp_proto_unreachable()` translate ICMP conditions into PMTU updates, dst redirects, retransmission, or state-machine events.
- Endpoint lookup uses `sctp_ep_hashtable`, `sctp_hash_endpoint()`, and `sctp_unhash_endpoint()`.
- Transport lookup uses `sctp_transport_hashtable`, `rhltable`, `sctp_hash_transport()`, `sctp_unhash_transport()`, `sctp_addrs_lookup_transport()`, and `sctp_epaddr_lookup_transport()`.
- `__sctp_rcv_lookup_harder()` handles association discovery through INIT/INIT-ACK address parameters, AUTH plus ASCONF scans, and ADD-IP ASCONF address parameters.

## Control Flow

Inbound processing starts in `sctp_rcv()`. Non-host packets, undersized packets, invalid checksums, invalid addresses, failed policy checks, and socket-filter rejects are discarded with SCTP MIB accounting. After address extraction through the current `sctp_af`, the code first tries exact association lookup by local/peer transport addresses. If that fails it performs harder lookup for INIT/INIT-ACK or AUTH/ASCONF cases, then falls back to endpoint lookup and eventually the control endpoint for OOTB processing.

Once a receiver is found, `sctp_chunkify()` creates an SCTP chunk wrapper, records the receiver, SCTP header, source/destination addresses, and transport, then takes the socket bottom-half lock. If the socket is owned by user context or the new accepted socket is not ready, the skb is queued to backlog with an extra association/endpoint hold. Otherwise `sctp_inq_push()` directly schedules state-machine processing through the inqueue callback.

ICMP receive flow adjusts skb network/transport offsets to the embedded packet, calls `sctp_err_lookup()`, performs tag validation, dispatches IPv4-specific error handling in `sctp_v4_err_handle()`, and releases the lock/ref with `sctp_err_finish()`.

## Dependencies

This file depends heavily on `net/sctp/sctp.h`, `net/sctp/sm.h`, SCTP checksum helpers, Linux skb/socket/XFRM/filter APIs, ICMP conversion tables, `rhashtable`, and reuseport support. Address extraction and validation are delegated through registered `struct sctp_af` implementations from `protocol.c` and `ipv6.c`.

## Integration Points

- Called by IPv4 `sctp4_rcv()`, IPv6 `sctp6_rcv()`, and UDP tunnel receive handlers.
- Feeds `sctp_inq_push()` from `inqueue.c`, which in turn drives state-machine chunk processing.
- Calls `sctp_retransmit()` from `outqueue.c` after PMTU changes.
- Exposes transport and endpoint hash operations used by association, bind, procfs, and socket lifecycle code.
- ICMP helpers are called from `protocol.c` IPv4, `ipv6.c` IPv6, and UDP-encapsulation error paths.

## Risks

The main risks are lifetime and locking mistakes around socket migration, backlog queuing, and transport/endpoint reference handoff. Association lookup must avoid accepting spoofed ICMP or OOTB packets, so verification-tag and address-parameter parsing bounds are security-sensitive. GSO SCTP frames are intentionally excluded from deeper chunk walking because linearized boundaries cannot be trusted there. Reuseport endpoint selection also depends on matching bind address and namespace/device constraints.

## Test/Build Signals

Build coverage needs `CONFIG_IP_SCTP` plus IPv4; IPv6 paths require `CONFIG_IPV6`. Runtime signals include `/proc/net/sctp/snmp` counters such as `SctpInSCTPPacks`, `SctpChecksumErrors`, `SctpOutOfBlues`, `SctpInPktSoftirq`, `SctpInPktBacklog`, and `SctpInPktDiscards`. Focused tests should cover normal receive, OOTB ABORT/SHUTDOWN-COMPLETE discard, INIT/INIT-ACK address-parameter lookup, AUTH/ASCONF lookup, socket backlog migration, ICMP PMTU/protocol-unreachable handling, and UDP-encapsulated error lookup.
