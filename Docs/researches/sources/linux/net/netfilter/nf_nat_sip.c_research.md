# Research: sources/linux/net/netfilter/nf_nat_sip.c

## Purpose
`nf_nat_sip.c` implements the NAT companion for the conntrack SIP helper. It rewrites SIP and SDP payload fields so signalling, related signalling expectations, and RTP/RTCP media expectations remain reachable after address or port translation. The module registers the `"sip"` NAT helper and exposes a `struct nf_nat_sip_hooks` table through the global RCU hook pointer consumed by the SIP conntrack parser.

## Important APIs/Data Structures
- `struct nf_conntrack_nat_helper nat_helper_sip` is registered under `NAT_HELPER_NAME` so conntrack helper infrastructure can associate NAT behavior with SIP traffic.
- `struct nf_nat_sip_hooks sip_hooks` publishes callbacks for SIP message rewriting, TCP sequence adjustment, generic SIP expectations, SDP address and port rewriting, session-level SDP rewriting, and RTP/RTCP media expectations.
- `struct nf_ct_helper_expectfn sip_nat` registers `nf_nat_sip_expected()` as the named expectation NAT callback for SIP.
- `mangle_packet()` is the central payload edit helper. It chooses TCP or UDP NAT mangling, translates offsets from SIP parser positions to transport payload positions, updates checksums and sequence adjustment state through NAT helpers, then reloads the data pointer and length.
- `map_addr()` and `map_sip_addr()` compare parsed SIP URIs against original/reply conntrack tuples and rewrite them to the translated tuple-side address and port.
- `nf_nat_sip_expect()` and `nf_nat_sdp_media()` rewrite conntrack expectations before registration so related signalling or media flows arrive at NAT-adjusted addresses and ports.

## Control Flow
Module initialization registers the NAT helper, stores `sip_hooks` into `nf_nat_sip_hooks` with RCU assignment, and registers the `"sip"` expectation callback. Exit unregisters all three surfaces and waits for an RCU grace period.

For ordinary SIP messages, `nf_nat_sip()` first determines whether the packet is a request or response. Requests may have their request URI mapped. The function then handles the topmost Via header, optional `maddr=`, `received=`, and `rport=` parameters, Contact headers, and From/To headers. On reply packets with a Cisco forced destination port, it rewrites the UDP destination port and forces checksum fixup through `nf_nat_mangle_udp_packet()`. Any failed payload rewrite logs through `nf_ct_helper_log()` and drops the packet.

For expected SIP-related flows, `nf_nat_sip_expect()` selects the externally reachable destination address, saves the original expectation address and port, flips the expected direction, assigns `nf_nat_sip_expected()`, finds an available translated port, and rewrites the SIP payload URI if the tuple changed. `nf_nat_sip_expected()` later applies destination NAT for the fresh related connection and, for media flows, tries to find a paired expectation so source NAT can be made symmetric with RTP/RTCP expectations.

For SDP, `nf_nat_sdp_addr()`, `nf_nat_sdp_port()`, and `nf_nat_sdp_session()` rewrite SDP headers and refresh `Content-Length` when payload sizes change. `nf_nat_sdp_media()` prepares RTP and RTCP expectations, searches for an available even/odd port pair, registers both expectations with `NF_CT_EXP_F_SKIP_MASTER`, and rewrites the media port if NAT moved it.

## Dependencies
This file depends on conntrack core, helper data, expectations, sequence adjustment, NAT helper packet mangling, and SIP/SDP parser APIs declared through `nf_conntrack_sip.h`. It also depends on transport metadata from IPv4/IPv6 tuple hashes and on TCP/UDP headers for offset and checksum handling. RCU protects publication of the hook table, while expectation locking is used when scanning paired expectations.

## Integration Points
- `nf_nat_sip_hooks` is the main integration point with the SIP conntrack helper; the parser calls these hooks when it discovers rewriteable SIP or SDP fields.
- `nf_ct_helper_expectfn_register()` exposes the `"sip"` expectation NAT function to conntrack expectation handling.
- `nf_nat_helper_register()` integrates module lifetime with netfilter helper registration and module alias lookup.
- `nf_ct_seqadj_set()` is used for TCP SIP payload size deltas so later packets can be sequence-adjusted.
- `nf_nat_exp_find_port()`, `nf_ct_expect_related()`, and `nf_ct_unexpect_related()` coordinate related connection setup for signalling and media.

## Risks
Offset handling is fragile because SIP parser offsets are relative to the SIP data pointer while NAT mangle helpers expect offsets relative to the transport payload. Every successful rewrite must reload `*dptr` and adjust `*datalen`; missing either would leave later parser calls using stale memory or lengths. SDP media expectations also require careful unwind: if RTCP registration or media-port mangling fails after RTP registration, the code must unexpect already-registered expectations. IPv6 text formatting differs between URI contexts and SDP contexts, so delimiter handling in `sip_sprintf_addr()` and `sip_sprintf_addr_port()` is important. The forced Cisco destination port path writes transport headers directly and depends on `skb_ensure_writable()` plus UDP checksum fixup.

## Test/Build Signals
This module is controlled by the kernel netfilter SIP NAT helper configuration and should build with conntrack SIP, NAT helper, expectation, and sequence-adjustment support enabled. Useful runtime signals are helper log messages such as "cannot mangle SIP message", "all ports in use for SIP", and "all ports in use for SDP media". Behavior-sensitive tests should cover IPv4 and IPv6 SIP URIs, TCP sequence adjustment after payload length changes, Via parameters, Contact/From/To rewrites, forced destination ports, SDP `Content-Length` updates, and RTP/RTCP expectation allocation and rollback.
