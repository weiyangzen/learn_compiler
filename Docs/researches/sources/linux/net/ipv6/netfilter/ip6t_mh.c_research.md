# Research: sources/linux/net/ipv6/netfilter/ip6t_mh.c

## Purpose
`ip6t_mh.c` implements the IPv6 xtables `mh` match for Mobility Header packets. It matches a configured Mobility Header type range.

## Important APIs/Data Structures
The module registers one `struct xt_match` named `mh` with `.proto = IPPROTO_MH`. Rule data is `struct ip6t_mh`, including a type range and inversion flags. Packet data is read as `struct ip6_mh`.

## Control Flow
The match rejects fragments by requiring `par->fragoff == 0`. It reads the Mobility Header at `par->thoff`, hotdrops truncated packets, requires `ip6mh_proto == IPPROTO_NONE`, and compares `ip6mh_type` against the configured inclusive range with optional inversion.

## Dependencies
Dependencies include Mobile IPv6 header definitions from `<net/mip6.h>`, xtables, IPv6 packet metadata from `ip6t_do_table`, and skb safe header access.

## Integration Points
The match is selected by `CONFIG_IP6_NF_MATCH_MH` and is invoked only for rules matching Mobility Header protocol. It complements `mip6.c`, which validates Mobility Header structure for rawv6 consumers.

## Risks
The match hotdrops invalid payload-proto or tiny MH packets, so malformed traffic can be dropped rather than ignored. Fragmented MH packets never match because the type field may not be safely available.

## Test/Build Signals
Build signals include registration of `mh`. Runtime signals include successful type-range matches on non-fragmented MH packets, `-EINVAL` for unknown inversion flags, and hotdrop for truncated or invalid-proto MH headers.
