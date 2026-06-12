# Research: sources/linux/include/linux/netfilter/ipset/pfxlen.h

## Purpose
`pfxlen.h` provides ipset prefix-length and mask helpers for IPv4 and IPv6 address ranges. It exposes precomputed netmask/hostmask maps and small inline operations used by net and hash set types.

## Important APIs/Data Structures
- `ip_set_netmask_map[]` and `ip_set_hostmask_map[]` are external arrays of `union nf_inet_addr` indexed by prefix length.
- `ip_set_netmask()` and `ip_set_netmask6()` return IPv4 and IPv6 network masks.
- `ip_set_hostmask()` and `ip_set_hostmask6()` return IPv4 and IPv6 host masks.
- `ip_set_range_to_cidr()` converts an IPv4 address range to CIDR form.
- `ip_set_mask_from_to()` normalizes a start/end IPv4 range around a CIDR mask.
- `ip6_netmask()` applies an IPv6 network mask in place.

## Control Flow
Set code validates a prefix length, indexes the mask maps, and applies the returned masks to normalize keys or compute range boundaries. For IPv4 ranges, `ip_set_range_to_cidr()` can derive the next CIDR chunk, and `ip_set_mask_from_to()` can update a `from`/`to` pair for iteration or storage.

## Dependencies
The header depends on byte-order helpers, `linux/netfilter.h` for `union nf_inet_addr`, and `net/tcp.h` indirectly for networking types used by consumers. Mask arrays and `ip_set_range_to_cidr()` are implemented outside this header.

## Integration Points
The helpers are used by ipset types that support network prefixes, range expansion, or IPv6 masked keys. They integrate with generic ipset address handling and with netfilter's address union representation.

## Risks
Prefix-length bounds are not checked in the inline accessors, so callers must ensure valid indices for IPv4 and IPv6. IPv4 helper return values mix `__be32` and forced host-order `u32`; byte-order misuse can corrupt matching. In-place IPv6 masking mutates the supplied address.

## Test/Build Signals
Tests should cover prefix lengths 0, host length, and mid-range values for IPv4 and IPv6; range-to-CIDR conversion across boundaries; and masked set lookups for network prefixes. Sparse byte-order warnings are especially relevant.
