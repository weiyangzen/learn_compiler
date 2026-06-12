# Research: sources/linux/net/netfilter/xt_ipcomp.c

## Purpose
`xt_ipcomp.c` implements the `ipcomp` match for IPsec IPComp packets. It filters by the IPComp CPI/SPI field using an inclusive range.

## Important APIs/data structures
The module consumes `struct xt_ipcomp`, especially `spis[]` and inversion flags. `spi_match()` performs range comparison, `comp_mt()` reads the IPComp header, and `comp_mt_check()` validates inversion flags. `comp_mt_reg[]` registers IPv4 and IPv6 matches.

## Control flow
Packet matching rejects non-initial fragments, reads the IPComp header from `par->thoff`, hotdrops on unreadable headers, converts the CPI/SPI to host order, and applies the configured range and inversion. Rule insertion rejects unknown inversion bits.

## Dependencies
Dependencies include x_tables, skbuff header access, IPComp header definitions, and IPv4/IPv6 netfilter registration.

## Integration points
Aliases `ipt_ipcomp` and `ip6t_ipcomp` expose the match. It complements IPsec ESP/policy matching for compressed IPsec traffic.

## Risks
Only the IPComp header is visible; compressed payload content is outside this module. Fragment and tiny-header handling must remain strict to avoid bypasses.

## Test/build signals
Build requires IPComp header definitions and xtables. Tests should cover CPI range boundaries, inversion, invalid flags, IPv4/IPv6 insertion, non-initial fragments, and truncated headers causing hotdrop.
