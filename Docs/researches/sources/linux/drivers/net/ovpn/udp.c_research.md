# Research: sources/linux/drivers/net/ovpn/udp.c

## Purpose
This file implements OpenVPN-over-UDP socket encapsulation, receive demultiplexing, peer lookup, endpoint-aware output routing, and UDP socket attach/detach.

## Important APIs/Data Structures
- `ovpn_udp_socket_attach()` installs UDP tunnel callbacks and `sk_user_data`.
- `ovpn_udp_socket_detach()` clears UDP encapsulation state.
- `ovpn_udp_send_skb()` prepares encrypted skbs for transport send.
- Internal `ovpn_udp_encap_recv()` classifies incoming UDP payloads and dispatches DATA_V2 packets to ovpn receive.
- Internal IPv4/IPv6 output helpers route and transmit encapsulated skbs.

## Control Flow
Receive first validates the socket is ovpn-owned, pulls enough bytes after the UDP header to parse the opcode, drops DATA_V1, returns non-DATA_V2 packets to userspace, and looks up DATA_V2 peers by peer id or transport address when peer id is undefined. It then removes the UDP header and calls `ovpn_recv()`. Transmit reads the peer bind under RCU, chooses IPv4 or IPv6 output, uses dst cache when possible, repairs invalid local source addresses, and calls UDP tunnel xmit helpers. Socket destroy frees peers using the closed socket.

## Dependencies
It depends on UDP tunnel APIs, routing, dst cache, IPv4/IPv6 address checks, local bind, peer, proto, socket, and stats APIs.

## Integration Points
`socket.c` uses attach/detach for UDP wrappers. Peer floating and local endpoint learning in `peer.c` use source/destination data from received UDP skbs. Netlink requires UDP peers to provide remote endpoints at creation.

## Risks
Route/cache invalidation, local address learning, and endpoint floating are race-prone. UDP sockets can be shared across peers, so `sk_user_data` ownership and kref release must remain consistent. The source snapshot shows an apparent stray brace in the IPv6 output area, which would be a compile blocker if not an artifact.

## Test/Build Signals
Signals include DATA_V2 receive by peer id and undefined peer id, control packet passthrough to userspace, DATA_V1 drops, IPv4/IPv6 output with dst cache reuse/reset, UDP socket sharing, and peer cleanup on socket destroy.
