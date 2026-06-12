# Research: sources/linux/net/ipv6/ip6_udp_tunnel.c

## Purpose
This small module provides common IPv6 UDP tunnel helpers: creating kernel UDP/IPv6 sockets, transmitting an skb with UDP plus IPv6 outer headers, and looking up/caching IPv6 routes for UDP tunnel endpoints.

## Important APIs/data structures
- `udp_sock_create6()` creates and configures a kernel `AF_INET6` datagram socket from `struct udp_port_cfg`.
- `udp_tunnel6_xmit_skb()` pushes a UDP header and an IPv6 header around an existing skb and sends it with `ip6tunnel_xmit()`.
- `udp_tunnel6_dst_lookup()` builds a `struct flowi6` from `struct ip_tunnel_key`, ports, mark, DS field, and output interface, then returns a route dst and selected source address.
- `struct dst_cache` support is optional under `CONFIG_DST_CACHE`.

## Control flow
Socket creation calls `sock_create_kern()`, optionally sets v6-only and bind-ifindex constraints, binds the local address/port, optionally connects a peer address/port, configures UDPv6 checksum behavior, and returns the socket or releases it on error. Transmit prepends UDP, sets length and checksum, attaches the dst, prepends IPv6, fills flow, payload length, next header, hop limit, and addresses, then delegates to the IPv6 tunnel xmit helper. Route lookup first tries the dst cache, otherwise performs `ip6_dst_lookup_flow()`, rejects routes whose egress device is the tunnel device, caches the result, and returns the chosen source address.

## Dependencies
The file depends on UDP core APIs, UDP tunnel helpers, IPv6 route lookup, IPv6 checksum helpers, `ip6tunnel_xmit()`, kernel socket APIs, network namespaces, and optional dst-cache support.

## Integration points
FOU/GUE and other UDP-based tunnel drivers can reuse these helpers for socket setup, IPv6 UDP encapsulation, and route lookup. The route helper integrates with XFRM through `ip6_dst_lookup_flow()` and with tunnel metadata through `struct ip_tunnel_key`.

## Risks
Checksum disabling must match tunnel protocol expectations and IPv6 checksum requirements. Route caching must not hide circular routes, stale source addresses, or mark/oif changes. `udp_tunnel6_xmit_skb()` assumes enough headroom for both headers and that the caller has prepared payload and dst ownership correctly.

## Test/build signals
Build with IPv6 UDP tunnel users and `CONFIG_DST_CACHE` both enabled and disabled. Runtime tests should cover socket bind/connect failure paths, v6-only behavior, bind-to-device, checksum on/off, dst-cache hit/miss, source-address selection, circular route rejection, and successful UDP-encapsulated IPv6 output.
