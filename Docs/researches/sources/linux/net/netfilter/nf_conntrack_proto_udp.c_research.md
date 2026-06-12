# Research: sources/linux/net/netfilter/nf_conntrack_proto_udp.c

## Purpose
This file implements UDP conntrack packet validation, timeout refresh, stream promotion, optional timeout-policy netlink support, and the UDP `struct nf_conntrack_l4proto` registration.

## Important APIs/Data Structures
- `udp_timeouts[]` stores default unreplied and replied stream timeouts.
- `udp_error()` validates header presence, UDP length, and checksum when required.
- `nf_conntrack_udp_packet()` refreshes timeouts and promotes bidirectional UDP flows to assured streams after a short activity window.
- `struct nf_conn->proto.udp.stream_ts` records the earliest time a replied flow can be treated as a stream.
- `nf_conntrack_l4proto_udp` provides tuple netlink helpers and cttimeout conversion hooks.

## Control Flow
The packet tracker rejects malformed packets via `-NF_ACCEPT` if the UDP header is absent, length is too small/large, or checksum validation fails in prerouting. On a new unconfirmed conntrack, it sets `stream_ts` to two seconds in the future. Without a reply, it refreshes the unreplied timeout. With a reply, it initially keeps the shorter timeout, then after the stream timestamp passes it uses the replied timeout and sets `IPS_ASSURED` unless `IPS_NAT_CLASH` is present.

## Dependencies
Dependencies include UDP/IP headers, checksum helpers, conntrack event cache, timeout support, logging, and optional flowtable/netlink/cttimeout support.

## Integration Points
`nf_conntrack_proto.c` initializes per-net UDP defaults and dispatches UDP packets here. Standalone sysctl exposes unreplied, stream, and optional flowtable offload UDP timeouts. Netlink uses common port tuple serializers.

## Risks
UDP has no handshake, so the two-second promotion heuristic is a policy tradeoff. Packets with zero checksum are accepted. NAT clash flows intentionally avoid `IPS_ASSURED`, keeping them easier to expire. Checksum validation only applies in prerouting when sysctl enables it.

## Test/Build Signals
Tests should cover short/truncated UDP packets, checksum failures, zero checksum acceptance, unreplied timeout refresh, replied flow before and after two seconds, `IPS_ASSURED` event generation, NAT clash behavior, cttimeout conversion, and offload timeout initialization when flowtable is enabled.
