# Research: sources/linux/drivers/net/wireguard/socket.c

## Purpose
This file manages WireGuard UDP sockets, endpoint routing, packet output, and UDP receive handoff.

## Important APIs/Data Structures
- `wg_socket_init()` creates/rebinds IPv4 and IPv6 UDP sockets for a listen port.
- `wg_socket_reinit()` atomically swaps sockets and releases old ones.
- `wg_socket_send_buffer_to_peer()` and `wg_socket_send_skb_to_peer()` send control/data packets to a peer endpoint.
- `wg_socket_send_buffer_as_reply_to_skb()` replies to an incoming packet's source.
- `wg_socket_endpoint_from_skb()`, `wg_socket_set_peer_endpoint()`, `wg_socket_set_peer_endpoint_from_skb()`, and `wg_socket_clear_peer_endpoint_src()` manage endpoint state.
- Internal `wg_receive()` is the UDP encapsulation receive callback.

## Control Flow
Device open or netlink port changes call `wg_socket_init()`, which creates UDP sockets, sets options, installs the receive callback, and swaps them into the device under RCU. Outbound send resolves the peer endpoint and cached route/source, applies fwmark and DSCP, and sends through IPv4 or IPv6 UDP tunnel helpers. Incoming UDP packets call `wg_receive()`, which retrieves the owning device and hands the SKB to `wg_packet_receive()`.

## Dependencies
It depends on peer/device structures, queueing receive entry points, endpoint locks, RCU socket pointers, UDP tunnel APIs, IPv4/IPv6 routing, dst cache, net namespaces, fwmark, and SKB helpers.

## Integration Points
- `device.c` initializes/reinitializes sockets on up/down/destruct and namespace exit.
- `send.c` uses socket output for all WireGuard messages.
- `receive.c` receives packets through this file's UDP callback.
- `netlink.c` updates listen port, fwmark, and peer endpoints.

## Risks
- Endpoint roaming and source-address cache invalidation are subtle, especially across namespace/fwmk/port changes.
- Socket replacement must be RCU-safe and avoid delivering packets to freed device state.
- IPv4/IPv6 routing and DSCP/ECN propagation must preserve expected tunnel behavior.
- Dead endpoints or missing sockets must drop cleanly without leaking SKBs.

## Test/Build Signals
- Runtime signals include listen port binding, port changes, IPv4/IPv6 send/receive, endpoint roaming, namespace exit, and fwmark route changes.
- Build requires UDP tunnel and IP routing APIs.
