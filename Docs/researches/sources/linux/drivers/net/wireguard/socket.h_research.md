# Research: sources/linux/drivers/net/wireguard/socket.h

## Purpose
This header declares WireGuard socket and endpoint helper APIs used across configuration, send, receive, and device lifecycle code.

## Important APIs/Data Structures
- Socket lifecycle: `wg_socket_init()` and `wg_socket_reinit()`.
- Send helpers: `wg_socket_send_buffer_to_peer()`, `wg_socket_send_skb_to_peer()`, and `wg_socket_send_buffer_as_reply_to_skb()`.
- Endpoint helpers: `wg_socket_endpoint_from_skb()`, `wg_socket_set_peer_endpoint()`, `wg_socket_set_peer_endpoint_from_skb()`, and `wg_socket_clear_peer_endpoint_src()`.
- `net_dbg_skb_ratelimited` macro formats debug endpoint information when dynamic debug or DEBUG is enabled.

## Control Flow
The header has no runtime flow. It defines the socket contract: device/netlink code manages sockets and endpoints, send code emits packets, and receive/debug paths extract endpoint data from SKBs.

## Dependencies
It includes Linux netdevice, UDP, VLAN, and Ethernet headers, and relies on peer/device forward declarations from included users.

## Integration Points
- Used by `device.c`, `send.c`, `receive.c`, and `netlink.c`.
- Endpoint operations manipulate `struct endpoint` from `peer.h`.
- Debug macro depends on `wg_socket_endpoint_from_skb()`.

## Risks
- The non-DEBUG `net_dbg_skb_ratelimited` macro signature differs from the DEBUG form in the source, so call sites must match expected build configurations.
- Socket helper APIs hide RCU and endpoint locking; callers must respect ownership and lifetime assumptions.

## Test/Build Signals
- Compile coverage catches send/endpoint prototype drift.
- Runtime coverage comes from socket rebinds, peer endpoint updates, replies, and data/control sends.
