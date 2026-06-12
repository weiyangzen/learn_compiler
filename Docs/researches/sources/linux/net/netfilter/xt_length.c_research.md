# Research: sources/linux/net/netfilter/xt_length.c

## Purpose
`xt_length.c` implements the `length` match, filtering packets by total skb length.

## Important APIs/data structures
The match uses `struct xt_length_info`, containing inclusive minimum and maximum length plus inversion. `length_mt()` compares `skb->len`. `length_mt_reg[]` registers IPv4 and IPv6 entries.

## Control flow
Packet matching tests whether `skb->len` is inside the configured range and applies inversion. The module has no private allocation or complex checkentry path.

## Dependencies
Dependencies include x_tables and skbuff length metadata.

## Integration points
Aliases `ipt_length` and `ip6t_length` expose the match. It can combine with protocol, fragment, or mark rules to classify packets by observed size.

## Risks
`skb->len` reflects the packet shape at the current hook, so defragmentation, encapsulation, or prior transformations can change observed size. It is not necessarily the original wire length.

## Test/build signals
Build requires xtables. Tests should cover lower and upper boundaries, out-of-range packets, inversion, IPv4/IPv6 aliases, and hook positions where skb length may differ.
