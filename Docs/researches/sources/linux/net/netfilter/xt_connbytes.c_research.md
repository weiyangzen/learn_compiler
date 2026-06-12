# Research: sources/linux/net/netfilter/xt_connbytes.c

## Purpose
`xt_connbytes.c` implements the `connbytes` match, comparing per-connection packet count, byte count, or average packet size against a configured range.

## Important APIs/Data Structures
It consumes `struct xt_connbytes_info`, including `what`, `direction`, and a from/to range. Runtime reads `struct nf_conn_acct` counters from `nf_conn_acct_find()` and uses atomic64 packet/byte counters for original and reply directions.

## Control Flow
Runtime gets conntrack, finds accounting counters, computes the requested metric for original, reply, or both directions, and compares it to the configured range. If `to < from`, the range is treated as inverted. Checkentry validates metric and direction, acquires conntrack, and enables conntrack accounting if it is disabled. Destroy releases conntrack support.

## Dependencies
The file depends on x_tables, nf_conntrack, nf_conntrack accounting, atomic counters, and 64-bit division helpers.

## Integration Points
It registers an `NFPROTO_UNSPEC` `connbytes` match and can operate across IPv4/IPv6 when conntrack accounting is present.

## Risks
Without conntrack or accounting extension on the connection, packets do not match. Checkentry can force accounting on for the namespace, which has global performance implications. Average packet size handles zero packets by leaving metric zero.

## Test/Build Signals
Build with conntrack accounting. Test packet/byte/avg modes, original/reply/both directions, normal and inverted ranges, accounting auto-enable, untracked packets, and destroy-time conntrack release.
