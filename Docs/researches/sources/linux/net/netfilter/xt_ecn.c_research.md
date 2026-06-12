# Research: sources/linux/net/netfilter/xt_ecn.c

## Purpose
`xt_ecn.c` implements the `ecn` match for Explicit Congestion Notification fields. It matches IP ECN bits and optional TCP ECE/CWR flags.

## Important APIs/data structures
The module uses `struct xt_ecn_info`, including `operation`, `invert`, `ip_ect`, and TCP flag settings. Helpers include `match_tcp()`, `match_ip()`, `match_ipv6()`, `ecn_mt4()`, `ecn_mt6()`, and per-family check functions.

## Control flow
Checkentry rejects unknown operation or inversion bits and ensures TCP flag matching is only configured when the rule protocol is TCP. Packet matching first evaluates IP ECN codepoints from IPv4 TOS or IPv6 traffic class, then optionally reads the TCP header at `par->thoff` to compare ECE/CWR flags. Header read failures hotdrop.

## Dependencies
Dependencies include x_tables, IPv4/IPv6 iptables entry metadata, TCP headers, and ECN helper macros.

## Integration points
The match registers IPv4 and IPv6 entries and exposes `ipt_ecn` and `ip6t_ecn`. It interacts with congestion-control policy, QoS marking, and TCP flag inspection.

## Risks
Misconfigured TCP operations on non-TCP rules are caught at insertion, but extension-header or fragment behavior still depends on netfilter-provided offsets. TCP header truncation must hotdrop to avoid accepting evasive packets.

## Test/build signals
Build requires xtables and TCP/IP headers. Tests should cover ECN codepoints, TCP ECE/CWR flags, inversion, non-TCP check rejection, truncated TCP headers, IPv4 and IPv6 paths, and module alias loading.
