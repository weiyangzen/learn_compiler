# Research: sources/linux/net/netfilter/xt_tcpmss.c

## Purpose
`xt_tcpmss.c` implements the `tcpmss` match, filtering TCP packets by the TCP Maximum Segment Size option.

## Important APIs/data structures
The match consumes `struct xt_tcpmss_match_info`, containing an MSS range and inversion flag. `tcpmss_mt()` scans TCP options for `TCPOPT_MSS`. `tcpmss_mt_reg[]` registers IPv4 and IPv6 protocol-specific matches.

## Control flow
Packet matching rejects fragments, reads the TCP header, validates data offset, scans options for MSS, and compares the found value with the configured range. Header truncation or invalid option layout fails closed or hotdrops as appropriate.

## Dependencies
Dependencies include x_tables, TCP header definitions, skbuff header access, and IPv4/IPv6 registration.

## Integration points
Aliases `ipt_tcpmss` and `ip6t_tcpmss` expose the match. It pairs with TCPMSS clamping targets and MTU diagnostic rules.

## Risks
TCP option parsing is sensitive to malformed option lengths, tiny headers, and fragments. No-MSS and out-of-range cases must remain distinct.

## Test/build signals
Build requires TCP headers and xtables. Tests should cover MSS in range, below/above range, absent MSS option, inversion, malformed options, too-small data offset, fragments, and IPv4/IPv6 registration.
