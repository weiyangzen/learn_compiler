# Research: sources/linux/net/ipv6/netfilter/ip6t_frag.c

## Purpose
`ip6t_frag.c` implements the IPv6 xtables `frag` match for Fragment extension header fields. It matches fragment identification ranges and selected fragment/reserved-bit properties.

## Important APIs/Data Structures
The module registers one `struct xt_match` named `frag`. Rule data is `struct ip6t_frag`, including identification range, flags such as first/more/last/reserved checks, and inversion flags. Packet parsing uses `ipv6_find_hdr`, `skb_header_pointer`, and `struct frag_hdr`.

## Control Flow
The match locates `NEXTHDR_FRAGMENT`. Missing headers return false; parse errors hotdrop. It then checks identification range, reserved bits, first-fragment offset, more-fragments bit, and not-more-fragments bit according to the configured flags.

## Dependencies
Dependencies include IPv6 extension-header parsing, skb header access, netfilter xtables, `ip6_tables.h`, and `ip6t_frag.h`.

## Integration Points
The match is built by `CONFIG_IP6_NF_MATCH_FRAG` and runs as a legacy ip6tables match in any table/hook combination accepted by xtables.

## Risks
Fragment matching can only inspect fields present in the Fragment header; higher-layer matches on non-first fragments remain constrained by `ip6t_do_table` fragment handling. Reserved-bit checks can drop or fail to match unusual packets.

## Test/Build Signals
Build signals include successful `xt_register_match` for `frag`. Runtime signals include matching configured fragment IDs and MF/first/last properties, rule insertion rejecting unknown inversion flags, and hotdrop for truncated Fragment headers.
