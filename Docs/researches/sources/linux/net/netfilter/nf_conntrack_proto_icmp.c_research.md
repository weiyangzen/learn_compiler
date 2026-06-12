# Research: sources/linux/net/netfilter/nf_conntrack_proto_icmp.c

## Purpose
This file implements IPv4 ICMP conntrack tuple extraction, tuple inversion, packet validation, ICMP error association with existing flows, and optional netlink/timeout policy support.

## Important APIs/Data Structures
- `icmp_pkt_to_tuple()` maps ICMP type, code, and echo identifier into tuple fields.
- `nf_conntrack_invert_icmp_tuple()` uses `invmap` to derive reply tuple types.
- `nf_conntrack_icmp_packet()` validates new ICMP query types and refreshes timeouts.
- `nf_conntrack_inet_error()` parses embedded inner headers and marks packets as related to existing conntracks.
- `nf_conntrack_icmpv4_error()` validates ICMP errors, checksum, type range, and calls the shared inet error path.
- `nf_conntrack_l4proto_icmp` registers ICMP protocol operations.

## Control Flow
New ICMP conntracks are only allowed for request-like types such as echo, timestamp, information request, and address mask request. Valid packets refresh the ICMP timeout. Error handling reads the outer ICMP header, optionally verifies checksum in prerouting, rejects unknown types, accepts non-error ICMP, and for errors looks up the inverted embedded tuple.

`nf_conntrack_inet_error()` finds the referenced connection in the appropriate zone, verifies that the outer destination address matches the found conntrack tuple destination, sets skb conntrack state to `IP_CT_RELATED` with reply flag if needed, and keeps the found conntrack reference attached to the skb.

## Dependencies
Dependencies include IPv4 ICMP headers, checksum helpers, conntrack tuple/core/zone APIs, timeout support, logging, and optional nfnetlink conntrack/cttimeout support.

## Integration Points
The IPv6 ICMP tracker reuses `nf_conntrack_inet_error()`. Protocol dispatch in `nf_conntrack_proto.c` returns this tracker for `IPPROTO_ICMP`, and standalone sysctl exposes the per-net timeout.

## Risks
Related-error classification is security-sensitive; the outer destination check prevents bogus ICMP packets from being attached to unrelated flows. Invalid packets generally return `-NF_ACCEPT`, signaling conntrack invalidity without necessarily dropping at this layer. Netlink tuple parsing only accepts invertible ICMP types.

## Test/Build Signals
Tests should cover echo request/reply tracking, invalid new ICMP types, checksum failures in prerouting, embedded TCP/UDP error association, outer/inner destination mismatch logging, timeout netlink round-trips, and IPv4-only `state->pf` rejection.
