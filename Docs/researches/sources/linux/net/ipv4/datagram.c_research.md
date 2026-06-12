# Research: sources/linux/net/ipv4/datagram.c

## Purpose
This file provides common IPv4 datagram socket helpers used by UDP/raw-style protocols. It implements connect handling for IPv4 datagram sockets and route-cache repair after dst cache invalidation.

## Important APIs and Data Structures
- `__ip4_datagram_connect()` performs unlocked IPv4 datagram connect logic.
- `ip4_datagram_connect()` wraps the unlocked helper with `lock_sock()`/`release_sock()`.
- `ip4_datagram_release_cb()` refreshes an obsolete socket dst cache.
- The code primarily mutates `struct inet_sock`, `struct flowi4`, `struct rtable`, and `sk_dst_cache`.

## Control Flow
Connect validates sockaddr size and `AF_INET`, clears the previous dst cache, chooses output interface/source address with multicast-specific handling, calls `ip_route_connect()`, rejects broadcast routes unless `SOCK_BROADCAST` is set, copies route-selected destination/source into the inet socket, rehashes if the receive source address is newly selected, marks reuseport state, sets `TCP_ESTABLISHED` for the datagram association, sets transmit hash and random IPv4 ID seed, and stores the dst.

The release callback runs under RCU, checks whether the cached dst is missing, obsolete, or invalid, and if needed rebuilds a flow from the inet socket and installs a fresh route from `ip_route_output_flow()`. It uses `sk_dst_set()` because UDP transmit can manipulate the dst cache without holding the socket lock.

## Dependencies
The file depends on IPv4 routing (`ip_route_connect()`, `ip_route_output_flow()`), inet socket flow initialization, multicast address handling, socket locking, reuseport helpers, IP statistics, and dst cache APIs.

## Integration Points
Protocol implementations such as UDP and raw sockets can use `ip4_datagram_connect()` as their connect operation and `ip4_datagram_release_cb()` as their release callback. `af_inet.c` dispatches datagram socket connect calls to protocol `connect` methods that commonly rely on this file.

## Risks
Route selection must correctly handle multicast output interface/source overrides and L3 master devices. Broadcast protection depends on route flags and `SOCK_BROADCAST`. Rehashing after setting `inet_rcv_saddr` is necessary for lookup correctness; missing it would break receive delivery. The release callback deliberately handles dst updates under RCU and without the usual socket-lock assumptions, making cache lifetime and concurrency important.

## Test and Build Signals
Build signals are part of core IPv4 `obj-y` through `datagram.o`. Runtime tests should cover UDP/raw connect to unicast, multicast, and broadcast destinations; autobind interactions; route failures and `IPSTATS_MIB_OUTNOROUTES`; reuseport connected sockets; and dst cache invalidation followed by send after route changes.
