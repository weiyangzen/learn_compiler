# Research: sources/linux/net/ipv4/xfrm4_output.c

## Purpose
This file contains the IPv4-specific outbound XFRM/IPsec output wrapper and local error reporting for IPv4 transformed packets.

## Important APIs/data structures
- `xfrm4_output()` is the public IPv4 XFRM output entry used by IPv4 XFRM state registration.
- `__xfrm4_output()` decides whether to continue plain dst output or call generic `xfrm_output()`.
- `xfrm4_local_error()` reports local EMSGSIZE/path-MTU errors to the owning socket.
- Important skb fields include `skb_dst(skb)->xfrm`, `IPCB(skb)->flags`, `IPSKB_REROUTED`, and `skb->encapsulation`.

## Control flow
`xfrm4_output()` wraps output in `NF_HOOK_COND` at `NFPROTO_IPV4`/`NF_INET_POST_ROUTING`. The hook is skipped when `IPSKB_REROUTED` is already set. The callback `__xfrm4_output()` checks for an XFRM state under netfilter builds; if no state remains, it marks the packet rerouted and calls `dst_output()`. Otherwise it passes the skb to `xfrm_output()` for transform processing.

`xfrm4_local_error()` chooses the inner IPv4 header for encapsulated packets and the outer IPv4 header otherwise, then calls `ip_local_error()` with `EMSGSIZE`, destination address, socket destination port, and MTU.

## Dependencies
The file depends on IPv4 netfilter hooks, destination output, generic XFRM output, IPv4 header helpers, ICMP/local error semantics, and socket fields from `inet_sk`.

## Integration points
`xfrm4_state.c` registers `xfrm4_output` and `xfrm4_local_error` in `xfrm4_state_afinfo`. IPv4 routing/dst output calls into this path for packets with XFRM bundle state. Netfilter POST_ROUTING can inspect or modify outbound transformed packets.

## Risks
The reroute flag prevents repeated postrouting processing; mishandling it could loop packets or skip required hooks. Local error reporting must pick the correct header when encapsulation is present so PMTU feedback is delivered for the actual inner flow. The conditional no-XFRM fallback is netfilter-specific and must stay aligned with XFRM bundle state semantics.

## Test/build signals
Build coverage depends on `CONFIG_NETFILTER` for the fallback branch. Runtime signals include outbound IPsec packet traversal through POST_ROUTING, successful ESP/AH output through `xfrm_output`, rerouted cleartext fallback, and PMTU/EMSGSIZE delivery to UDP/TCP sockets over XFRM paths.
