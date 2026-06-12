# Research: sources/linux/net/ipv6/inet6_connection_sock.c

## Purpose
`inet6_connection_sock.c` provides IPv6 routing and transmit helpers for connection-oriented INET sockets. It prepares `flowi6` keys for request sockets and established sockets, refreshes cached IPv6 destinations, and sends corked socket data through `ip6_xmit()`.

## Important APIs/Data Structures
`inet6_csk_route_req()` builds a route for a request socket using `struct inet_request_sock`, optional IPv6 extension options, ports, mark, uid, and security classification. `inet6_csk_route_socket()` builds and stores a route for a full socket using `struct inet_sock`, `struct ipv6_pinfo`, and socket marks/options.

`inet6_csk_xmit()` is the exported transmit path. It uses the socket cork flow at `inet_sk(sk)->cork.fl.u.ip6`, validates the cached destination with `__sk_dst_check()`, and calls `ip6_xmit()`.

## Control Flow
Request routing clears the caller-provided `flowi6`, fills protocol, remote/local addresses, ports, interface, mark, uid, and security metadata, then optionally resolves a new destination through `ip6_dst_lookup_flow()`.

Socket routing similarly fills a `flowi6` from socket state, applies ECN with `IP6_ECN_flow_xmit()`, accounts for IPv6 options via `fl6_update_dst()`, resolves the route, and caches it with `ip6_dst_store()`.

Transmit first tries the socket destination cache using `np->dst_cookie`. On cache miss it resolves a route, stores soft errors on failure, frees the skb, and returns the route error. On success it attaches the destination without a reference and sends via `ip6_xmit()` under RCU protection.

## Dependencies
The file depends on IPv6 route lookup (`ip6_dst_lookup_flow()`), IPv6 output (`ip6_xmit()`), socket destination caching, security flow classification, ECN helpers, and IPv6 extension-option handling.

## Integration Points
TCPv6 and other connection-oriented IPv6 protocols use these helpers for SYN-ACK/request routing and established socket output. The exported `inet6_csk_xmit()` is the main integration point for upper transport code.

## Risks
The flow destination may be temporarily rewritten by routing options and then restored after route lookup, so callers must not assume `fl6->daddr` remains unchanged during lookup. Error handling frees the skb on route failure. RCU protection around IPv6 options must remain paired with route and transmit operations that dereference `np->opt`.

## Test/Build Signals
Build coverage needs IPv6 and INET connection socket support. Runtime signals include successful TCPv6 connection establishment, correct source-route/final-destination behavior when IPv6 options are present, route-cache reuse, and soft-error propagation when route lookup fails.
