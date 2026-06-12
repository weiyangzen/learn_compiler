# Research: sources/linux/net/ipv4/xfrm4_input.c

## Purpose
This file implements IPv4-specific XFRM/IPsec receive completion and ESP-in-UDP decapsulation. It handles transport-mode reinjection, UDP encapsulated ESP receive, GRO for ESP-in-UDP, and the generic IPv4 XFRM receive entry point.

## Important APIs/data structures
- `xfrm4_transport_finish()` finalizes transport-mode packets after XFRM input.
- `xfrm4_udp_encap_rcv()` is exported as the UDP encapsulation receive callback for ESP-in-UDP sockets.
- `xfrm4_gro_udp_encap_rcv()` is exported as the GRO receive callback for ESP-in-UDP.
- `xfrm4_rcv()` is exported and delegates to `xfrm4_rcv_spi()`.
- The code uses `XFRM_MODE_SKB_CB`, `xfrm_offload`, `NAPI_GRO_CB`, `udp_sk(sk)->encap_type`, and the ESP offload entry in `inet_offloads`.

## Control flow
`xfrm4_transport_finish()` restores the original protocol from XFRM skb control data, rebuilds the IPv4 total length and checksum, and either returns directly for GRO offload or reinjects through the IPv4 PRE_ROUTING netfilter hook into `xfrm4_rcv_encap_finish()`. The finish helper routes the skb if it has no dst, queues transformed packets through `xfrm_trans_queue`, and ultimately calls `dst_input`.

ESP-in-UDP receive enters `__xfrm4_udp_encap_rcv()`. It checks that the socket has UDP encapsulation enabled, pulls enough payload to classify keepalive, IKE/non-ESP marker, or ESP data, strips the UDP header and optional marker, adjusts IPv4 total length, and positions the transport header at ESP. `xfrm4_udp_encap_rcv()` then calls `xfrm4_rcv_encap()` for ESP or consumes invalid/keepalive packets.

GRO classification inspects the UDP payload at the GRO offset, rejects keepalive/IKE packets, sets the transport header to ESP, marks the original protocol as UDP, and invokes ESP GRO receive if registered.

## Dependencies
The file depends on IPv4 routing/input, netfilter IPv4 hooks, XFRM core, UDP socket encapsulation fields, GRO helpers, and ESP net offload registration.

## Integration points
`udp.c` installs `xfrm4_udp_encap_rcv` and `xfrm4_gro_udp_encap_rcv` when `UDP_ENCAP_ESPINUDP` and UDP GRO are configured. `xfrm4_protocol.c` provides `xfrm4_rcv_encap()` and the ESP protocol handler chain. Netfilter sees transport-mode packets during reinjection.

## Risks
Payload classification must distinguish keepalive, IKE, and ESP correctly or packets will be lost or exposed to the wrong layer. Header pulling and length adjustment are sensitive to paged skbs and malformed lengths. GRO needs to preserve enough L2/L3 state for reinjection when XFRM GRO offload is used.

## Test/build signals
Build signals include exported XFRM UDP encapsulation symbols and `CONFIG_XFRM` consumers in UDP socket options. Runtime signals include ESP-in-UDP NAT traversal, IKE pass-through on encapsulation sockets, keepalive consumption, transport-mode XFRM receive, GRO ESP-in-UDP aggregation, and netfilter PRE_ROUTING traversal after decapsulation.
