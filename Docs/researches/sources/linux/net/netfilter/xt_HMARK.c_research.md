# Research: sources/linux/net/netfilter/xt_HMARK.c

## Purpose
`xt_HMARK.c` implements the `HMARK` target, deriving `skb->mark` from a stable hash over packet or conntrack tuple fields.

## Important APIs/Data Structures
`struct hmark_tuple` contains masked source, destination, ports, and protocol. Configuration comes from `struct xt_hmark_info`, including masks, set values, hash seed, modulus, and offset. Hashing uses `jhash_3words()` and `reciprocal_scale()`.

## Control Flow
Runtime either extracts tuple data from conntrack original/reply tuples or directly from packet headers. IPv4 and IPv6 packet extraction handle ICMP/ICMPv6 errors by hashing inner headers when available; fragments and ICMP traffic omit ports. Ports are normalized so bidirectional flows hash consistently. The final mark is `reciprocal_scale(hash, hmodulus) + hoffset`. Checkentry rejects zero modulus and inconsistent SPI/port or L3/protocol-mask combinations.

## Dependencies
The file depends on x_tables, jhash, IPv4/IPv6 parsing, optional conntrack, and protocol-port offset helpers.

## Integration Points
It registers `HMARK` for IPv4 and optional IPv6. It integrates with policy routing, tc, or later netfilter rules through `skb->mark`.

## Risks
When conntrack is requested but absent for a packet, the target leaves the mark unchanged. Fragment handling intentionally ignores ports. Hash stability relies on endian-normalization and consistent masks across nodes.

## Test/Build Signals
Build with and without conntrack and IPv6. Test packet and conntrack modes, ICMP error inner-header hashing, fragments, SPI/port validation, zero modulus rejection, and bidirectional mark consistency.
