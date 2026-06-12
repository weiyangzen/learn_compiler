# Research: sources/linux/include/net/netfilter/nf_tproxy.h

## Purpose
Declares transparent proxy socket lookup and assignment helpers for IPv4 and IPv6, including listener/established lookup modes and local address selection.

## Important APIs/Data Structures
`enum nf_tproxy_lookup_t` selects listener or established lookup. Inline helpers test transparent sockets, deschedule timewait sockets, and assign sockets to sk_buffs with `skb_orphan()` and `skb->sk`. IPv4 APIs choose local address and perform UDP/TCP socket lookups; IPv6 APIs do the same when IPv6 is enabled, with stubs otherwise.

## Control Flow
A TPROXY rule resolves the target local address, looks up an eligible transparent socket in listener or established mode, handles timewait sockets if needed, and attaches the selected socket to the skb before the packet is delivered locally.

## Dependencies
Depends on socket transparency state, inet timewait sockets, sk_buffs, IPv4/IPv6 addresses, net devices, network namespaces, and conditional IPv6 support.

## Integration Points
Used by nftables/xtables TPROXY and socket-matching paths to divert traffic to local proxy sockets without changing the destination address visible to the application.

## Risks
Only transparent sockets should receive nonlocal traffic; missing the transparency check would break isolation. Timewait handling must release references correctly. IPv6 stubs return NULL or destination defaults when disabled, so dual-stack callers need family checks.

## Test/Build Signals
Runtime signals include successful diversion to transparent TCP/UDP listeners, correct established socket lookup, safe timewait descheduling, and no socket assignment when transparency or family support is absent.
