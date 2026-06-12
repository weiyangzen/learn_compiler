# Research: sources/linux/net/ipv4/netfilter/ipt_ah.c

## Purpose
Implements the IPv4 `ah` xtables match for IPsec Authentication Header packets, matching the AH SPI against a configured range with optional inversion.

## Important APIs/Data Structures
Registers `ah_mt_reg`, an `xt_match` named `"ah"` for `NFPROTO_IPV4`, protocol `IPPROTO_AH`, with payload `struct ipt_ah`. The important fields are `spis[0]`, `spis[1]`, and `invflags`.

## Control Flow
The match rejects non-initial fragments because the AH header may not be present. It safely fetches `struct ip_auth_hdr` at `par->thoff`; if unavailable, it marks `par->hotdrop` and returns false. Otherwise it compares the packet SPI with the configured min/max range and applies inversion. Checkentry rejects unknown inversion flags.

## Dependencies
Depends on IPv4 netfilter match registration, skb header access helpers, IPsec AH header definitions, and x_tables protocol matching.

## Integration Points
Loaded by `ip_tables.c` when an IPv4 rule references `-m ah`. Kconfig exposes it as `CONFIG_IP_NF_MATCH_AH`; the match is protocol-scoped to AH traffic.

## Risks
Fragment handling is intentionally conservative. Tiny or truncated packets trigger hotdrop because the rule requested inspection but the header cannot be read. Range/inversion semantics must match userspace iptables expectations.

## Test/Build Signals
Tests should cover matching SPI ranges, inverted ranges, non-fragment versus later-fragment behavior, truncated AH headers causing hotdrop, and checkentry rejection of unknown flags.
