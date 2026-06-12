# Research: sources/linux/include/net/netfilter/nf_nat_helper.h

## Purpose
Declares helper routines for application-level NAT helpers that rewrite TCP or UDP payloads and coordinate expected connections with their master conntrack.

## Important APIs/Data Structures
`__nf_nat_mangle_tcp_packet()` rewrites TCP payload spans with optional sequence adjustment. `nf_nat_mangle_tcp_packet()` wraps it with adjustment enabled. `nf_nat_mangle_udp_packet()` rewrites UDP payload data. `nf_nat_follow_master()` applies master-derived NAT information to an expected conntrack, and `nf_nat_exp_find_port()` selects a usable expectation port.

## Control Flow
A protocol helper identifies payload bytes that embed addresses or ports, calls the TCP or UDP mangle helper with offsets and replacement bytes, then creates expectations whose related conntracks follow the master translation and chosen port.

## Dependencies
Depends on sk_buffs, conntrack objects, conntrack expectation objects, and conntrack direction metadata.

## Integration Points
Integrates with NAT-aware conntrack helpers such as protocols that negotiate secondary connections. It extends the central NAT API without defining a specific protocol helper in this header.

## Risks
Payload offsets and replacement lengths must match the transport header and application data; wrong values can desynchronize TCP sequence adjustment or invalidate UDP checksums. Expectation port selection must avoid collisions while preserving helper semantics.

## Test/Build Signals
Build signals require NAT helper users to resolve these helpers. Runtime signals include successful payload rewrite, correct TCP sequence adjustment, valid checksums, and related expected flows inheriting master NAT state.
