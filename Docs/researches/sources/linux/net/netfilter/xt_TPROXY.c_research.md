# Research: sources/linux/net/netfilter/xt_TPROXY.c

## Purpose
`xt_TPROXY.c` implements the xtables `TPROXY` target for transparent proxying TCP/UDP packets to local sockets while optionally modifying the skb mark.

## Important APIs/Data Structures
Revision 0 uses `struct xt_tproxy_target_info`; revision 1 uses `struct xt_tproxy_target_info_v1` with `union nf_inet_addr`. Runtime uses `nf_tproxy_get_sock_v4/v6()`, local address helpers, `nf_tproxy_handle_time_wait4/6()`, `nf_tproxy_sk_is_transparent()`, and `nf_tproxy_assign_sock()`.

## Control Flow
Checkentry enables IPv4 or IPv6 defragmentation and requires an uninverted `-p tcp` or `-p udp` match. Runtime rejects fragments, reads transport ports, looks up an established socket, computes local address/port defaults, handles TCP `TIME_WAIT`, then looks for a transparent listener. On success it updates `skb->mark`, assigns the socket, and accepts; otherwise it drops.

## Dependencies
The file depends on x_tables, IPv4/IPv6 table entry parsing, nf_tproxy, TCP/UDP socket lookup, inet socket helpers, and defragmentation modules.

## Integration Points
It registers `TPROXY` in the mangle table at prerouting for IPv4 revisions 0 and 1 and optional IPv6 revision 1.

## Risks
Checkentry enables defrag before protocol validation; if validation later fails, disable is not called through destroy because the rule is not installed. Runtime drop-on-failure semantics differ from nft tproxy's `NFT_BREAK` behavior. Transparent listener configuration is required.

## Test/Build Signals
Build with IPv4 and optional IPv6 tproxy. Test TCP/UDP protocol validation, fragments, transparent and non-transparent listeners, mark mask/value behavior, `TIME_WAIT`, defrag enable/disable, and failed checkentry cleanup behavior.
