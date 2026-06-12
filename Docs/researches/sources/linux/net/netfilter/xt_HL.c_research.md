# Research: sources/linux/net/netfilter/xt_HL.c

## Purpose
`xt_HL.c` implements IPv4 TTL and IPv6 Hop Limit modification targets.

## Important APIs/Data Structures
IPv4 uses `struct ipt_TTL_info`; IPv6 uses `struct ip6t_HL_info`. Supported modes set, increment, or decrement the field. IPv4 checksum adjustment uses `csum_replace2()`.

## Control Flow
The target ensures the IP header is writable, computes the new TTL/Hop Limit according to mode, clamps increments/decrements into the 0-255 range, updates the header, and continues. Checkentry rejects invalid modes and zero increments/decrements.

## Dependencies
The file depends on x_tables, IPv4/IPv6 headers, skb writability helpers, and IPv4 checksum helpers.

## Integration Points
It registers `TTL` for IPv4 and `HL` for IPv6 in the mangle table.

## Risks
Dropping on non-writable headers can surprise callers. TTL/Hop Limit can be set to zero, but increment/decrement by zero is rejected. IPv6 needs no header checksum update.

## Test/Build Signals
Build IPv4 and IPv6 target variants. Test set/inc/dec modes, invalid modes, zero non-set operations, checksum updates for IPv4, and boundary clamping.
