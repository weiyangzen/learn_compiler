# Research: sources/linux/include/uapi/linux/pfkeyv2.h

## Purpose
This header defines the PF_KEY v2 userspace ABI for IPsec security association and security policy management, following RFC 2367 plus Linux extensions.

## Important APIs/Data Structures
Core packed structures include `sadb_msg`, `sadb_ext`, `sadb_sa`, `sadb_lifetime`, `sadb_address`, `sadb_key`, `sadb_ident`, `sadb_sens`, `sadb_prop`, `sadb_comb`, `sadb_supported`, `sadb_alg`, `sadb_spirange`, and Linux extension structs for policy, SA2, IPsec requests, NAT traversal, security contexts, migration addresses, and filters. Constants define message types, SA flags, SA states, SA types, authentication algorithms, encryption algorithms, compression algorithms, extension types, and identity types.

## Control Flow
Userspace sends PF_KEY messages beginning with `struct sadb_msg`, followed by one or more length-tagged extensions. The kernel processes commands such as get SPI, add/update/delete SA, acquire, register, dump, SPD operations, NAT-T mapping, and migration. Replies use sequence and PID fields to correlate responses.

## Dependencies
The header includes `<linux/types.h>` and uses packed fixed-width fields plus big-endian fields for SPI and NAT traversal ports.

## Integration Points
The ABI integrates with IPsec key management daemons, setkey-style tools, and kernel XFRM/IPsec state and policy management. It is a legacy alternative or companion to netlink XFRM interfaces.

## Risks
PF_KEY lengths are in 64-bit units by convention, and packed structures must be parsed carefully. Message and extension compliance is constrained by RFC 2367, and the header warns against arbitrary modification. Algorithm ID ranges include private allocations and legacy aliases. Variable data follows several structs, so bounds validation is critical.

## Test/Build Signals
Build tests should verify packed struct sizes noted in comments. Runtime tests should register SATYPEs, add/query/delete SAs with required extensions, dump SPD/SAD state, validate NAT-T extensions, and confirm malformed length or unsupported algorithm messages are rejected.
