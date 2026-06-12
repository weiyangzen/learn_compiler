# Research: sources/linux/net/ipv4/udp_offload.c

## Purpose
This file provides IPv4 UDP GSO/UFO and GRO support, including plain UDP L4 segmentation, UDP tunnel segmentation, tunnel GRO dispatch, checksum fixups, and registration of UDP offload callbacks with the IPv4 protocol offload table.

## Important APIs/data structures
- `udpv4_offload_init()` registers UDP offload callbacks for `IPPROTO_UDP`.
- `skb_udp_tunnel_segment()` and `__skb_udp_tunnel_segment()` segment encapsulated UDP tunnel packets.
- `__udp_gso_segment()` handles UDP L4 GSO and fraglist cases.
- `udp4_ufo_fragment()` is the IPv4 UDP GSO/UFO entry point.
- `udp4_gro_receive()` and `udp4_gro_complete()` are the IPv4 UDP GRO callbacks.
- Under `CONFIG_NET_UDP_TUNNEL`, `udp_tunnel_update_gro_lookup()` and `udp_tunnel_update_gro_rcv()` maintain tunnel GRO socket lookup and optimize dispatch with static calls when exactly one tunnel type is active.

## Control flow
Tunnel GRO registration tracks per-net singleton UDP tunnel sockets in `net->ipv4.udp_tunnel_gro[]` and tracks unique GRO receive functions in `udp_tunnel_gro_types`. With one active type, the file enables a static call; with zero or multiple types, it falls back to per-socket callback dispatch.

Transmit segmentation checks whether the skb is UDP tunnel, UDP L4 GSO, or legacy UFO. Tunnel segmentation pulls the outer tunnel header, segments the inner packet using either MAC or IP protocol offload callbacks, then pushes outer headers back on every segment and updates UDP length/checksum. Plain UDP L4 GSO validates checksum geometry, optionally uses fraglist segmentation, splits with `skb_segment`, and adjusts UDP length/checksum per segment.

Receive GRO validates the UDP header and checksum, optionally looks up an encapsulation socket when UDP encap is enabled, then either aggregates plain UDP segments (`udp_gro_receive_segment`) or dispatches into the tunnel GRO callback. Completion sets UDP length, checksum seed, GSO type, and tunnel flags.

## Dependencies
The file depends on skb GSO/GRO helpers, IPv4/IPv6 offload tables, UDP lookup from `udp.c`, UDP tunnel socket metadata, checksum helpers, static calls/static keys, and device feature bits such as `NETIF_F_GRO_UDP_FWD`, `NETIF_F_GRO_FRAGLIST`, `NETIF_F_GSO_UDP_L4`, and checksum offload flags.

## Integration points
It integrates with tunnel users through `udp_sk(sk)->gro_receive` and `gro_complete`, with `setup_udp_tunnel_sock()` through GRO registration, and with IPv4 networking by installing `net_hotdata.udpv4_offload` into `inet_add_offload`. XFRM and secpath are considered when deciding whether outer checksum offload is safe.

## Risks
Checksum correctness is the critical risk, especially when segmentation rewrites addresses/ports, handles partial GSO, remcsum, fraglists, or encapsulated skbs with IPsec state. GRO must avoid merging packets that could later land in a tunnel unexpectedly. Static-call optimization must be disabled permanently if the configured maximum tunnel type count is exceeded.

## Test/build signals
Build signals include `CONFIG_NET_UDP_TUNNEL`, tunnel protocol configs contributing to `UDP_MAX_TUNNEL_TYPES`, and successful `inet_add_offload`. Runtime signals include UDP GSO send tests, GRO aggregation counters, tunnel GRO for VXLAN/Geneve/FoU/XFRM, checksum validation, fraglist GRO, and device feature fallback from hardware to software segmentation.
