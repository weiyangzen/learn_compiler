# Research: sources/linux/net/netfilter/xt_dscp.c

## Purpose
`xt_dscp.c` implements `dscp` and `tos` xtables matches. It filters IPv4 and IPv6 packets using the DSCP bits or the broader TOS/traffic-class byte.

## Important APIs/data structures
The file consumes `struct xt_dscp_info` and `struct xt_tos_match_info`. Helpers include IPv4 and IPv6 DSCP extractors, `dscp_mt_check()`, `tos_mt()`, and revisioned entries in `dscp_mt_reg[]`.

## Control flow
`dscp_mt_check()` rejects DSCP values outside the valid six-bit range. Packet matching extracts the DS field from IPv4 TOS or IPv6 traffic class, compares with the configured value, and applies inversion. The `tos` variant masks and compares the configured TOS byte.

## Dependencies
Dependencies include x_tables, IPv4/IPv6 header accessors, and DSCP/TOS helper macros from netfilter headers.

## Integration points
The module exposes aliases `ipt_dscp`, `ip6t_dscp`, `ipt_tos`, and `ip6t_tos`. It connects QoS marking semantics with firewall policy matching.

## Risks
DSCP and ECN share the same header byte, so masking must preserve the intended field semantics. IPv4 and IPv6 extraction paths must remain consistent for equivalent traffic-class values.

## Test/build signals
Build requires xtables and IPv6 conditional support. Tests should cover DSCP bounds checking, TOS masks, inversion, IPv4 TOS extraction, IPv6 traffic-class extraction, and userspace aliases for both match names.
