# Research: sources/linux/net/ipv6/netfilter/ip6t_ipv6header.c

## Purpose
`ip6t_ipv6header.c` implements the IPv6 xtables `ipv6header` match. It classifies which IPv6 extension headers and terminal protocol headers are present and compares that set against rule flags.

## Important APIs/Data Structures
The module registers one `struct xt_match` named `ipv6header`. Rule data is `struct ip6t_ipv6header_info`, containing `matchflags`, `invflags`, and `modeflag`. The code uses masks such as `MASK_HOPOPTS`, `MASK_ROUTING`, `MASK_FRAGMENT`, `MASK_AH`, `MASK_DSTOPTS`, `MASK_ESP`, `MASK_NONE`, and `MASK_PROTO`.

## Control Flow
Starting from `ipv6_hdr(skb)->nexthdr`, the match walks extension headers while `nf_ip6_ext_hdr` says the current header is an extension. It marks each known header type, handles `NEXTHDR_NONE` and ESP as terminal cases, computes header lengths for fragment/AH/options, and stops when a non-extension protocol is reached. Soft mode checks that all requested bits are present with inversion handling; hard mode requires exact flag equality or inequality.

## Dependencies
Dependencies include IPv6 extension-header classification, skb header access, `ip6t_ipv6header.h`, and xtables registration.

## Integration Points
The match is built by `CONFIG_IP6_NF_MATCH_IPV6HEADER` and invoked from legacy ip6tables rules to test extension-header presence before more specific matches.

## Risks
The parser must avoid walking past skb length; short headers return false or hotdrop depending on access failure. ESP is treated as a terminal marker because encrypted content cannot be inspected. Hard-mode inversion is constrained to `0x00` or `0xff` by checkentry.

## Test/Build Signals
Build signals include successful registration of `ipv6header`. Runtime signals include matching expected masks for packets with hop-by-hop/routing/fragment/AH/destination headers, false for malformed chains, and `-EINVAL` for invalid hard-mode inversion flags.
