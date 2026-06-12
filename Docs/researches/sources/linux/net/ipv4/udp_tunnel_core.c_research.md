# Research: sources/linux/net/ipv4/udp_tunnel_core.c

## Purpose
This file provides common IPv4 UDP tunnel helpers for creating kernel UDP sockets, installing tunnel callbacks, notifying NIC offload state, transmitting encapsulated packets, releasing tunnel sockets, deriving receive metadata, and resolving tunnel destinations.

## Important APIs/data structures
- `udp_sock_create4()` creates, binds, optionally connects, and configures an IPv4 kernel UDP socket from `struct udp_port_cfg`.
- `setup_udp_tunnel_sock()` installs `struct udp_tunnel_sock_cfg` callbacks into `struct udp_sock`.
- `udp_tunnel_push_rx_port()`, `udp_tunnel_drop_rx_port()`, `udp_tunnel_notify_add_rx_port()`, and `udp_tunnel_notify_del_rx_port()` feed tunnel ports to NIC offload management.
- `udp_tunnel_xmit_skb()` prepends a UDP header, sets checksum state, and sends through `iptunnel_xmit()`.
- `udp_tun_rx_dst()` creates tunnel metadata from an incoming UDP packet.
- `udp_tunnel_dst_lookup()` performs IPv4 route lookup with optional `dst_cache`.

## Control flow
Socket creation uses `sock_create_kern`, optional `sock_bindtoindex`, `kernel_bind`, optional `kernel_connect`, and then sets `sk_no_check_tx` according to checksum policy. Setup clears multicast loopback, enables checksum conversion, stores user data, copies encapsulation callbacks (`encap_rcv`, error handlers, destroy, GRO receive/complete), enables UDP encapsulation, registers GRO receive, and if the socket is a broad kernel listener, adds it to GRO lookup.

Transmit flow pushes a UDP header, writes source/destination/length, clears IP options in `IPCB`, calls `udp_set_csum()`, then delegates to `iptunnel_xmit()`. Destination lookup first tries `dst_cache_get_ip4`, builds a `flowi4`, runs `ip_route_output_key`, rejects circular routes where output device equals tunnel device, updates the cache, and returns the selected source address.

## Dependencies
The file depends on kernel socket APIs, IPv4 routing, tunnel metadata, UDP core checksum helpers, UDP tunnel NIC helpers, destination cache support, and DSCP conversion helpers.

## Integration points
Tunnel drivers such as VXLAN, Geneve, FoU, and other UDP-based encapsulations use these helpers to own sockets and talk to UDP core. NIC offload integration goes through `udp_tunnel_nic_add_port`/`del_port` and the broader notification helpers under RTNL. Receive metadata uses `ip_tun_rx_dst` or `ipv6_tun_rx_dst` depending on inner family.

## Risks
Socket setup must keep callback installation and GRO registration consistent; missing cleanup can leave sockets in GRO lookup lists. `udp_tunnel_dst_lookup()` must avoid circular routing and must write back the actual selected source address. `udp_tunnel_sock_release()` relies on clearing RCU user data and synchronizing before shutdown to prevent callback use-after-free.

## Test/build signals
Build signals include exported symbols and module metadata for the IPv4 Foo-over-UDP tunnel support. Runtime signals include tunnel socket creation/bind/connect failures, tunnel transmit checksum behavior, `dst_cache` hits, NIC RX port notifications under RTNL, circular route rejection, and metadata correctness for received encapsulated packets.
