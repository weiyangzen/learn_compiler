# Research: sources/linux/net/netfilter/xt_socket.c

## Purpose
`xt_socket.c` implements the `socket` match for transparent proxying and socket-based packet classification.

## Important APIs/data structures
The module consumes revisioned `xt_socket_mtinfo1/2/3` flag structs. Core helpers are `socket_match()` for IPv4, `socket_mt6_v1_v2_v3()` for IPv6, and `socket_mt_enable_defrag()`. `socket_mt_reg[]` registers IPv4 revision 0-3 and optional IPv6 revision 1-3.

## Control flow
Checkentry validates revision-specific flags and enables defragmentation. Packet matching reuses `skb->sk` when it belongs to the current netns or performs slow socket lookup, rejects wildcard listeners unless allowed, rejects non-transparent sockets when requested, optionally restores `sk_mark` to `skb->mark`, releases looked-up sockets, and returns whether a usable socket was found. Destroy disables defrag.

## Dependencies
Dependencies include x_tables, nf_socket lookup helpers, TCP/UDP/ICMP socket infrastructure, and IPv4/IPv6 defrag modules.

## Integration points
Aliases `ipt_socket` and `ip6t_socket` expose the match. It is central to TPROXY-style prerouting/local-in rules.

## Risks
Socket lookup and reference handling are delicate. Defrag enable/disable must balance. Wildcard and transparent filtering protect against unintended interception by local services.

## Test/build signals
Build requires nf_socket and defrag support. Tests should cover established sockets, listeners, wildcard handling, transparent-only mode, restore-skmark, netns mismatch, IPv4/IPv6 registrations, hook restrictions, and defrag reference cleanup.
