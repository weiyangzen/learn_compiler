# Research: sources/linux/net/ipv6/netfilter/nf_tproxy_ipv6.c

## Purpose
This file provides IPv6 transparent proxy helper routines for netfilter. It selects local proxy addresses, handles TCP TIME_WAIT redirection, and performs listener or established socket lookups for TCP and UDP.

## Important APIs/Data Structures
Exported APIs are `nf_tproxy_laddr6()`, `nf_tproxy_handle_time_wait6()`, and `nf_tproxy_get_sock_v6()`. The lookup selector is `enum nf_tproxy_lookup_t`, with listener and established modes. The code uses IPv6 interface address lists, TCP and UDP IPv6 lookup helpers, and socket reference counting.

## Control Flow
`nf_tproxy_laddr6()` returns a user-specified local address unless it is `::`; otherwise it scans the input device's IPv6 addresses and chooses the first non-tentative, non-deprecated address, falling back to the original destination. `nf_tproxy_handle_time_wait6()` checks whether a TCP SYN hit a TIME_WAIT socket and tries to replace it with a listener lookup, descheduling the TIME_WAIT socket if successful. `nf_tproxy_get_sock_v6()` dispatches by protocol: TCP listener lookups use `inet6_lookup_listener()`, TCP established lookups use `__inet6_lookup_established()`, and UDP uses `udp6_lib_lookup()` with additional filtering by connected/wildcard state and lookup type.

## Dependencies
It depends on IPv6 address configuration state, TCP/UDP socket hash tables, transparent proxy shared helpers, skb header access, and device interface indexes.

## Integration Points
The helpers are used by IPv6 TPROXY targets/expressions and socket matching code. They integrate with the transport socket tables rather than creating hooks themselves.

## Risks
The address selection path runs under the inet6 device lock and must ignore tentative/deprecated addresses. Listener lookups must handle reference counts correctly. UDP filtering is subtle because connected sockets and wildcard listeners share lookup mechanisms but have different TPROXY semantics.

## Test/Build Signals
Signals include TPROXY redirect to explicit and implicit local addresses, TCP SYN to TIME_WAIT being redirected to a listener, TCP established lookup success, UDP listener/established filtering, and safe behavior when packets lack enough TCP header bytes.
