# Research: sources/linux/net/netfilter/xt_string.c

## Purpose
`xt_string.c` implements the `string` match, scanning packet bytes for a configured pattern using the kernel textsearch API.

## Important APIs/data structures
The match consumes `struct xt_string_info` and stores a `struct ts_config *` textsearch configuration in private data. `string_mt()` performs `skb_find_text()`. `string_mt_check()` prepares the config; `string_mt_destroy()` releases it.

## Control flow
Rule insertion validates offsets and creates the textsearch configuration using the requested algorithm and pattern. Packet matching scans the configured byte range and applies inversion based on whether the pattern is found. Destroy frees the textsearch configuration.

## Dependencies
Dependencies include x_tables, skbuff text search helpers, and kernel textsearch algorithms.

## Integration points
Aliases `ipt_string`, `ip6t_string`, and `ebt_string` expose the match. It integrates generic textsearch with netfilter rules across IP and bridge users.

## Risks
Payload scanning can be expensive and protocol/encoding-sensitive. Fragmented skb data must be handled by textsearch helpers. Offset validation prevents impossible or wraparound scans.

## Test/build signals
Build requires textsearch support and xtables. Tests should cover offsets, pattern found/not found, inversion, multiple algorithms, fragmented skbs, invalid offset ranges, and cleanup on rule deletion.
