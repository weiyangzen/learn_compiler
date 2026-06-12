# Research: sources/linux/net/ipv6/netfilter/ip6t_rt.c

## Purpose
`ip6t_rt.c` implements the IPv6 xtables `rt` match for Routing extension headers. It can match segments-left ranges, header length, routing type, reserved fields, and routing header address lists.

## Important APIs/Data Structures
The module registers one `struct xt_match` named `rt`. Rule data is `struct ip6t_rt`, including segments-left range, flags, inversion flags, routing type, header length, address count, and address array. Packet parsing uses `struct ipv6_rt_hdr`, `struct rt0_hdr`, `ipv6_find_hdr`, `skb_header_pointer`, and `ipv6_optlen`.

## Control Flow
The match locates `NEXTHDR_ROUTING`, validates header availability and length, then evaluates segments-left, optional length, and optional routing type. For type-0 specific checks, it may require zero reserved fields and compare configured addresses either strictly or non-strictly. Checkentry rejects unknown inversion flags, too many addresses, and type-0-only options unless `--rt-type 0` is specified without inversion.

## Dependencies
Dependencies include IPv6 extension-header parsing, skb safe header access, xtables, `ip6_tables.h`, and `ip6t_rt.h`.

## Integration Points
The match is built by `CONFIG_IP6_NF_MATCH_RT` and participates in legacy ip6tables rule evaluation through `ip6t_do_table`.

## Risks
Routing header type 0 is deprecated and security-sensitive; this match still exposes type-0-specific fields for compatibility. Address-list parsing depends on header length and can hotdrop truncated skbs. Non-strict address matching can match subsequences rather than exact lists.

## Test/Build Signals
Build signals include `xt_register_match` for `rt`. Runtime signals include correct segments-left/type/length matching, rejection of invalid type-0 option combinations, and false or hotdrop behavior for malformed routing headers.
