# Research: sources/linux/net/ipv6/exthdrs_core.c

## Purpose
`exthdrs_core.c` provides small IPv6 extension-header parsing helpers that are needed even when full IPv6 support is modular or absent from static components. The helpers classify extension headers, skip extension chains, find TLVs, and locate a requested header or final protocol.

## Important APIs/data structures
The exported APIs are `ipv6_ext_hdr()`, `ipv6_skip_exthdr()`, `ipv6_find_tlv()`, and `ipv6_find_hdr()`. They operate on `struct sk_buff`, `struct ipv6hdr`, `struct ipv6_opt_hdr`, fragment headers, AH headers, and optional flags such as `IP6_FH_F_FRAG`, `IP6_FH_F_AUTH`, and `IP6_FH_F_SKIP_RH`.

## Control flow
`ipv6_ext_hdr()` classifies well-known extension header numbers. `ipv6_skip_exthdr()` walks from a starting offset while the next header is recognized, stops on non-first fragments, handles AH length specially, and returns the first unparsable/final offset. `ipv6_find_tlv()` scans a single option header for a TLV type. `ipv6_find_hdr()` searches an extension chain for a target header or final protocol while recording fragment offsets and respecting routing-header skip/auth-stop flags.

## Dependencies
Dependencies are intentionally narrow: exported symbols, IPv6 definitions, skbuff header accessors, and basic fragment/AH/option header layout.

## Integration points
ICMPv6 uses `ipv6_skip_exthdr()` to avoid replying to ICMP errors. CALIPSO and other option code use `ipv6_find_tlv()`. Routing, netfilter, tunnels, and transport code can use `ipv6_find_hdr()` to discover inner protocol offsets.

## Risks
These helpers intentionally scan ahead despite RFC processing-order concerns; callers must understand that unknown discard-with-error options are not processed here. Fragment handling is subtle: non-first fragments expose the Fragment header's next-header value but may not contain the final transport header.

## Test/build signals
Build signals are the exported symbols. Tests should cover no-next-header termination, truncated extension chains, AH length handling, first versus later fragments, excessive extension-header counts, TLV padding and malformed lengths, and `ipv6_find_hdr()` flag combinations.
