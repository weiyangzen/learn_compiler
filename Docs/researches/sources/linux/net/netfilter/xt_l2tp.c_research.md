# Research: sources/linux/net/netfilter/xt_l2tp.c

## Purpose
`xt_l2tp.c` implements the `l2tp` match for L2TP header fields. It supports L2TP over UDP and L2TPv3 directly over IP for IPv4 and IPv6.

## Important APIs/data structures
The match consumes `struct xt_l2tp_info`, with flags for tunnel ID, session ID, version, and control/data type. Internal `struct l2tp_data` stores parsed values. Helpers include `l2tp_match()`, `l2tp_udp_mt()`, `l2tp_ip_mt()`, `l2tp_mt4()`, and `l2tp_mt6()`.

## Control flow
Checkentry validates flag combinations, version limits, v2 tunnel/session ID width, and the required enclosing protocol. Packet matching dispatches by IPv4 protocol or IPv6 discovered next header. UDP parsing reads L2TP flags and computes offsets for v2/v3 layouts; direct-IP parsing handles L2TPv3 session/control forms.

## Dependencies
Dependencies include x_tables, UDP headers, IPv4/IPv6 header helpers, `ipv6_find_hdr()`, L2TP UAPI constants, and protocol numbers.

## Integration points
Aliases `ipt_l2tp` and `ip6t_l2tp` expose the match. It integrates L2TP control/data-plane filtering into iptables/ip6tables.

## Risks
Header layout varies by version, packet type, and encapsulation mode, so offset calculation is the primary risk. L2TPv2 over direct IP is explicitly invalid. Fragments and truncated headers must fail closed.

## Test/build signals
Build requires L2TP and xtables headers. Tests should cover UDP v2 control/data, UDP v3 control/data, direct-IP v3 control/data, invalid versions, v2 ID overflow, missing protocol qualifiers, fragments, truncation, and IPv4/IPv6 paths.
