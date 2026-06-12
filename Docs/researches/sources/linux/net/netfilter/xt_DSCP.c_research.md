# Research: sources/linux/net/netfilter/xt_DSCP.c

## Purpose
`xt_DSCP.c` implements DSCP and TOS modification targets for IPv4 and IPv6 mangle tables.

## Important APIs/Data Structures
The DSCP path uses `struct xt_DSCP_info`; the TOS path uses `struct xt_tos_target_info`. It reads and writes DS fields with `ipv4_get_dsfield()`, `ipv4_change_dsfield()`, `ipv6_get_dsfield()`, and `ipv6_change_dsfield()`.

## Control Flow
DSCP targets compare the current DSCP value against the configured value, make the IP header writable, and update the DS field while preserving ECN bits. TOS targets compute a new value from mask/value settings and update if changed. DSCP checkentry rejects values above `XT_DSCP_MAX`.

## Dependencies
The file depends on x_tables, IPv4/IPv6 headers, skb writability helpers, and DS field helpers.

## Integration Points
It registers `DSCP` for IPv4 and IPv6 and revision-1 `TOS` for IPv4 and IPv6, all restricted to the mangle table.

## Risks
Writable-header failures drop packets. The IPv6 TOS path checks writability with `sizeof(struct iphdr)`, which is smaller than `struct ipv6hdr`; this is a notable maintenance signal even if surrounding skb assumptions make it safe in practice.

## Test/Build Signals
Build with IPv6 table support. Test DSCP bounds, ECN preservation, TOS mask/value transformations, unchanged packets continuing, and writable failure paths.
