# Research: sources/linux/net/ipv6/netfilter/ip6t_ah.c

## Purpose
`ip6t_ah.c` implements the IPv6 xtables `ah` match for IPsec Authentication Header packets. It lets rules match AH SPI ranges, header length, and reserved-field constraints.

## Important APIs/Data Structures
The module registers one `struct xt_match` named `ah`. Rule data is `struct ip6t_ah`, including SPI range, optional header length, reserved-field flag, and inversion flags. Packet parsing uses `ipv6_find_hdr`, `skb_header_pointer`, `struct ip_auth_hdr`, and `ipv6_authlen`.

## Control Flow
The match searches the IPv6 extension chain for `NEXTHDR_AUTH`. Missing AH returns false; parsing errors mark `par->hotdrop`. If an AH header is present, the match compares SPI against the configured inclusive range, applies optional length matching with inversion, and optionally requires reserved fields to be zero.

## Dependencies
Dependencies include IPv6 extension-header parsing, skb header access, xtables match registration, `ip6_tables.h`, and `ip6t_ah.h`.

## Integration Points
The match is selected by `CONFIG_IP6_NF_MATCH_AH` and can be used by legacy IPv6 iptables rules. It plugs into `ip6t_do_table` through the xtables match callback.

## Risks
Malformed extension headers can trigger hotdrop, so parser behavior affects packet drops rather than simple non-matches. The match only validates fields it exposes; AH cryptographic validation belongs to IPsec/XFRM, not this module.

## Test/Build Signals
Build signals include successful `xt_register_match` for `ah`. Runtime signals include matching AH packets by SPI range and length, rejecting unknown inversion flags at rule insertion, and hotdrop for truncated AH headers.
