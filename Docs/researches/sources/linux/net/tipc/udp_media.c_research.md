# Research: sources/linux/net/tipc/udp_media.c

## Purpose

`udp_media.c` implements the TIPC UDP bearer media. It converts between TIPC media addresses and IPv4/IPv6 UDP endpoints, creates and tears down UDP tunnel sockets, sends and receives encapsulated TIPC packets, handles multicast and replicast peer lists, and exposes UDP bearer configuration through netlink.

## Important APIs/Data Structures

- `struct udp_media_addr` stores protocol, UDP port, and IPv4 or IPv6 address in network byte order.
- `struct udp_replicast` stores one remote replicast peer, destination cache, RCU head, and list node.
- `struct udp_bearer` stores the generic TIPC bearer pointer, UDP socket, interface index, deferred cleanup work, and root replicast container.
- `udp_media_info` is the exported `struct tipc_media` implementation with send, enable, disable, address conversion, default priority/tolerance/window/MTU, type id, and name.
- Netlink APIs include `tipc_udp_nl_bearer_add()`, `tipc_udp_nl_add_bearer_data()`, and `tipc_udp_nl_dump_remoteip()`.

## Control Flow

Bearer enable parses nested UDP netlink attributes for local and remote addresses, validates address families, derives a node id if needed, finds the local net device, creates a UDP tunnel socket, initializes destination caches, stores media addresses on the generic bearer, and joins multicast or seeds the replicast peer list. The UDP tunnel receive callback is `tipc_udp_recv()`.

Sending calls `tipc_udp_send_msg()`, ensures enough headroom, sets the inner protocol, looks up the bearer private data, and either sends to a single remote address or clones the SKB for each replicast peer. `tipc_udp_xmit()` resolves cached or fresh IPv4/IPv6 routes and uses UDP tunnel transmit helpers.

Receive strips the UDP header, finds the attached `udp_bearer` and generic bearer through RCU, and passes packets to `tipc_rcv()` when the bearer is up. Link configuration packets can discover non-multicast replicast peers through source-address extraction and `tipc_udp_rcast_add()`.

Disable detaches the bearer from the socket, marks the socket dead, and schedules `cleanup_bearer()` so socket release and destination-cache destruction run outside the RTNL critical section.

## Dependencies

- Kernel IP/UDP, UDP tunnel, routing, multicast, IPv6-optional, workqueue, RCU, netdevice, and netlink APIs.
- TIPC `core.h`, `addr.h`, `net.h`, `bearer.h`, `netlink.h`, `msg.h`, and `udp_media.h`.
- Generic bearer state supplies media address storage, MTU, identity, and `tipc_rcv()` integration.

## Integration Points

- TIPC bearer management invokes `udp_media_info.enable_media`, `.disable_media`, and `.send_msg`.
- Netlink bearer configuration and dump code call the exported UDP netlink helpers.
- UDP tunnel socket callbacks deliver packets to the TIPC receive path.
- Discovery/link configuration traffic can dynamically add replicast peers.

## Risks

- IPv4/IPv6 address-family, multicast, scope-id, and interface-index handling must be exact to bind the correct device and route.
- Replicast cloning can amplify memory pressure and must correctly free original and cloned SKBs on partial failure.
- RCU protects bearer and peer-list access; cleanup must wait for network readers before freeing.
- Destination caches can become stale after route/device changes.
- MTU calculations depend on UDP/IP encapsulation overhead and the header guard in `udp_media.h`.

## Test/Build Signals

- Build coverage varies with `CONFIG_TIPC_MEDIA_UDP` and `CONFIG_IPV6`.
- Runtime tests should create IPv4 and IPv6 UDP bearers, multicast bearers, and replicast peers through netlink.
- Packet tests should verify encapsulated send/receive, remote peer dump, dynamic peer discovery from link-config packets, and clean disable with no use-after-free.
