# Research: sources/linux/net/netfilter/nft_nat.c

## Purpose
`nft_nat.c` implements nftables source and destination NAT expressions, including address ranges, protocol ranges, and netmap support.

## Important APIs/data structures
The private state is `struct nft_nat`, containing source register offsets for address/protocol ranges, NAT manipulation type, family, and flags. Key functions are `nft_nat_init()`, `nft_nat_eval()`, `nft_nat_validate()`, `nft_nat_setup_addr()`, `nft_nat_setup_proto()`, and `nft_nat_setup_netmap()`.

## Control flow
Init requires NAT type and at least an address or protocol register, validates SNAT/DNAT, validates the NAT family against table family, parses optional min/max address and protocol registers, sets NAT range flags, imports additional flags, and obtains conntrack namespace support. Validate requires IPv4, IPv6, or inet families, NAT chain dependency, and SNAT/DNAT-specific hooks. Evaluation obtains the conntrack entry, builds a NAT range from registers, optionally maps packet address bits through netmap, applies flags, and calls `nf_nat_setup_info()`. Inet-family eval runs only when configured family matches packet family or is inet.

## Dependencies
The file depends on nf_tables, nf_conntrack, nf_nat, IPv4/IPv6 headers, register parsing, and optional inet-family registration.

## Integration points
It registers expression name `nat` globally and, when enabled, an inet-family-specific variant. It integrates with nft NAT chain validation and conntrack namespace references.

## Risks
NAT setup assumes a conntrack entry is present; rule placement and NAT dependency validation are essential. Address register sizes differ between IPv4 and IPv6. Netmap mutates address ranges based on current packet source/destination bits and must match SNAT vs DNAT direction. Family mismatches in inet tables must be ignored safely.

## Test/build signals
Runtime tests should cover SNAT and DNAT, IPv4 and IPv6 address ranges, protocol ranges, netmap flags, inet table dispatch, invalid hook rejection, family mismatch rejection, and namespace ref cleanup on destroy.
