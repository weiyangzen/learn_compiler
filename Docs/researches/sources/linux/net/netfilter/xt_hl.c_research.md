# Research: sources/linux/net/netfilter/xt_hl.c

## Purpose
`xt_hl.c` implements TTL and Hop Limit matching. It exposes IPv4 `ttl` and IPv6 `hl` matches for equality, less-than, and greater-than comparisons.

## Important APIs/data structures
The module consumes `struct xt_ttl_info` and `struct ip6t_hl_info`. Check functions validate comparison modes, while `ttl_mt()` and `hl_mt6()` compare IPv4 `iph->ttl` or IPv6 `hop_limit`. `hl_mt_reg[]` registers IPv4 and IPv6 variants.

## Control flow
Rule insertion validates that the selected comparison mode is supported. Packet matching reads the fixed IP header already available in the skb, dispatches based on mode, and returns the comparison result.

## Dependencies
Dependencies include x_tables, IPv4/IPv6 header helpers, and netfilter TTL/Hop Limit UAPI structs.

## Integration points
Aliases `ipt_ttl` and `ip6t_hl` expose the module. It complements TTL/Hop Limit target modules by enabling policy based on observed hop counts.

## Risks
TTL/Hop Limit can be changed by routing or targets before this match depending on hook order. The IPv4 and IPv6 userspace structs are similar but not identical, so ABI separation matters.

## Test/build signals
Build requires xtables and IPv6 support for the IPv6 entry. Tests should cover equality, less-than, greater-than, invalid mode rejection, IPv4 TTL and IPv6 Hop Limit packets, and boundary values 0 and 255.
