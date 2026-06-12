# Research: sources/linux/net/bridge/netfilter/ebt_among.c

## Purpose
This file implements the legacy ebtables `among` match, which compares source and destination MAC addresses, optionally paired with IPv4 addresses, against packed wormhash tables supplied by userspace.

## Important APIs/data structures
The match registers `ebt_among_mt_reg` with variable match size and uses `struct ebt_among_info`, `struct ebt_mac_wormhash`, and `struct ebt_mac_wormhash_tuple`. Important helpers are `ebt_mac_wormhash_contains()`, `get_ip_src()`, `get_ip_dst()`, `ebt_mac_wormhash_check_integrity()`, and `ebt_among_mt_check()`.

## Control flow
Packet evaluation locates optional source and destination wormhashes from offsets in `ebt_among_info`, extracts Ethernet source/destination addresses, optionally extracts IPv4 addresses from IP or ARP payloads, and tests membership with optional negation flags. The check path validates offsets, alignment, pool sizes, total match size, ordering of source/destination hash blobs, and monotonic table integrity before the rule is accepted.

## Dependencies
It depends on xtables, bridge ebtables, IP and ARP header parsing, Ethernet address helpers, and UAPI structures in `ebt_among.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_AMONG` and is called by `ebtables.c` through `xt_match` dispatch. It is one of the special matches whose registered match size is `-1`, requiring compatibility handling in the ebtables core.

## Risks
The main risks are userspace-controlled offsets and lengths, so integrity checks must reject overflow, underflow, and misalignment. ARP/IP extraction returns false on malformed headers. Compat sizing must stay aligned with the variable-size wormhash layout.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_AMONG` and compat xtables where relevant. Runtime tests should load source-only, destination-only, both-hash, MAC-only, MAC/IP, negated, malformed-offset, and oversized-pool rules.
