# Research: sources/linux/include/net/udp_tunnel.h

## Purpose
This header defines common UDP tunnel socket creation, encapsulation callbacks, transmit helpers, metadata receive destinations, GRO/offload integration, and NIC UDP tunnel port notification APIs.

## Important APIs/Data Structures
- `struct udp_port_cfg` describes IPv4/IPv6 local and peer addresses, ports, bind interface, checksum policy, and v6-only behavior.
- `struct udp_tunnel_sock_cfg` holds encap receive/error/destroy and GRO callbacks installed on a UDP socket.
- `enum udp_parsable_tunnel_type` and `struct udp_tunnel_info` describe offload-notifiable tunnel types and ports.
- `struct udp_tunnel_nic_info` and `struct udp_tunnel_nic_ops` define driver-facing RX UDP tunnel port table operations.
- Helpers manage socket creation, transmit, offloads, GRO registration, NIC port add/delete/reset/dump, and RX metadata.

## Control Flow
Tunnel modules create a UDP socket from `udp_port_cfg`, install callbacks through `setup_udp_tunnel_sock()`, and call transmit helpers for IPv4 or IPv6 encapsulation. Receive paths invoke the configured encapsulation/GRO callbacks. Tunnel modules notify devices about UDP ports, and NIC drivers expose port-table capacity/callbacks so the core can push, delete, synchronize, dump, or reset hardware offload state.

## Dependencies
The header depends on UDP core, IP tunnel types, IPv6 conditionals, skbuff GSO flags, metadata destinations, netdevice notifier infrastructure, RTNL locking, and optional `CONFIG_NET_UDP_TUNNEL`/`CONFIG_INET` support.

## Integration Points
VXLAN, Geneve, VXLAN-GPE, and similar tunnel drivers use this interface. NIC drivers consume `udp_tunnel_nic_info` for RX checksum/offload hints, and netdevice notifications coordinate tunnel port state.

## Risks
The parsable tunnel list is deliberately narrow and best-effort; drivers must not depend on it for security or correctness. Hardware port notifications can be missed or reset, so reset/sync paths must be robust. Partial GSO and double-encapsulation paths mutate skb GSO metadata and inner protocol state. The header contains a suspicious duplicate opening brace in `udp_tunnel_cleanup_gro()`, which would be a compile signal if present in the active tree.

## Test/Build Signals
Build should cover IPv6 disabled, `CONFIG_INET` disabled, and UDP tunnel module enabled/disabled. Runtime tests should create IPv4/IPv6 tunnel sockets, exercise GRO callbacks, offload handling, NIC port add/delete/reset, netdevice notifier ordering, and double-encap GSO behavior.
