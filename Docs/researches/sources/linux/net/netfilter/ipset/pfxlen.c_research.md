# Research: sources/linux/net/netfilter/ipset/pfxlen.c

## Purpose
This file provides exported prefix-length lookup tables and an IPv4 range-to-CIDR helper used by ipset hash types. It is shared infrastructure rather than a set type.

## Important APIs/Data Structures
`PREFIXES_MAP` defines masks for prefix lengths 0 through 128 as four 32-bit words. `ip_set_netmask_map[]` stores network-byte-order masks using `htonl`, while `ip_set_hostmask_map[]` stores forced big-endian constants suitable for host-mask helpers. Both arrays are `const union nf_inet_addr` and exported with `EXPORT_SYMBOL_GPL`. `ip_set_range_to_cidr(u32 from, u32 to, u8 *cidr)` returns the largest IPv4 CIDR block starting at `from` and not exceeding `to`.

## Control Flow
The tables are built at compile time by redefining macro `E` twice over the same `PREFIXES_MAP`. `ip_set_range_to_cidr` scans candidate prefix lengths from `/1` to `/31`, finds the first prefix where `from` is aligned to the host mask and the computed last address is not after `to`, writes the CIDR, and returns the last address. If no wider block fits, it returns the single host `/32`.

## Dependencies
The file depends only on `linux/export.h` and `linux/netfilter/ipset/pfxlen.h`, which supplies `union nf_inet_addr`, `ip_set_hostmask`, and ordering helpers such as `after`.

## Integration Points
Hash set implementations use these exported maps for IPv4 and IPv6 netmasking and use `ip_set_range_to_cidr` to split IPv4 userspace ranges into CIDR entries before calling generated ADT functions.

## Risks
The same macro map feeds both IPv4 and IPv6, so an incorrect constant affects many set types. Byte-order differences between netmask and hostmask tables are intentional. `ip_set_range_to_cidr` does not represent full `0.0.0.0-255.255.255.255` as `/0`; callers that support `/0` need special handling.

## Test/Build Signals
Build signals are exported symbols resolving for ipset modules. Functional checks should cover every prefix length boundary, IPv6 mask lookups, IPv4 ranges aligned and unaligned to CIDR boundaries, single-host ranges, and callers with custom `/0` handling.
