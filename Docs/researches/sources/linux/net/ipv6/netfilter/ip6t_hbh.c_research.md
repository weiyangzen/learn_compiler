# Research: sources/linux/net/ipv6/netfilter/ip6t_hbh.c

## Purpose
`ip6t_hbh.c` implements two IPv6 xtables matches, `hbh` and `dst`, for Hop-by-Hop Options and Destination Options extension headers. It can match header length and a strict sequence of option type/length pairs.

## Important APIs/Data Structures
The module registers an array of `struct xt_match` entries. Rule data is `struct ip6t_opts`, including header length, option count, option descriptors, flags, and inversion flags. Packet parsing uses `ipv6_find_hdr`, `skb_header_pointer`, `struct ipv6_opt_hdr`, and `ipv6_optlen`.

## Control Flow
The shared `hbh_mt6` callback chooses `NEXTHDR_HOP` for the first registration and `NEXTHDR_DEST` for the second. It locates the header, validates the stated length against skb length, applies optional header-length matching, then, when option matching is requested, walks the options strictly in configured order. Pad1 is treated as a one-byte option; other options require a length byte. Non-strict option matching is explicitly rejected at check time.

## Dependencies
Dependencies include IPv6 extension-header helpers, skb safe header access, xtables registration, `ip6_tables.h`, and `ip6t_opts.h`.

## Integration Points
Kconfig symbol `IP6_NF_MATCH_OPTS` builds this module. `MODULE_ALIAS("ip6t_dst")` supports loading for the Destination Options alias. The matches are used by legacy ip6tables through the xtables extension path.

## Risks
The match relies on the registration array order to distinguish `hbh` from `dst`. Strict option matching can be brittle for packets with equivalent but reordered or padded options. Malformed headers can hotdrop or fail depending on where parsing fails.

## Test/Build Signals
Build signals include registering both `hbh` and `dst`. Runtime signals include correct length/option matching, `-EINVAL` for unknown inversion flags or non-strict mode, and false matches for packets whose extension length exceeds skb length.
