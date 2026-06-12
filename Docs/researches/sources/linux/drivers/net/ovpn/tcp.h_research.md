# Research: sources/linux/drivers/net/ovpn/tcp.h

## Purpose
This header declares the ovpn TCP transport interface used by socket lifecycle and packet transmit code.

## Important APIs/Data Structures
- `ovpn_tcp_init()` initializes static TCP proto/proto_ops wrappers.
- `ovpn_tcp_socket_attach()` takes over a connected TCP socket for a peer.
- `ovpn_tcp_socket_detach()` restores original TCP callbacks and detaches state.
- `ovpn_tcp_socket_wait_finish()` waits for TCP work and frees queued data.
- `ovpn_tcp_send_skb()` frames and transmits an skb over TCP.
- `ovpn_tcp_tx_work()` is the workqueue handler for deferred output.

## Control Flow
The header has no direct logic, but its comments define the send contract: TCP transmit prepends a packet-size header so the receiver can recover packet boundaries from the byte stream.

## Dependencies
It includes net, skb, type, peer, skb helper, and socket headers. The inclusion of `peer.h` means users also see the full peer structure.

## Integration Points
`socket.c` dispatches to these functions based on `IPPROTO_TCP`; peer/TCP worker state lives in `struct ovpn_peer`; transmit code calls `ovpn_tcp_send_skb()` after encryption.

## Risks
The header exposes workqueue and socket-lifecycle functions that must be called in the correct order: attach before send, detach before final free, and wait-finish before dropping TCP-specific queued state.

## Test/Build Signals
Build signals are prototype consistency with `tcp.c`. Runtime signals are successful TCP attach/detach, framed sends, deferred tx worker execution, and no use-after-free when a peer is deleted while TCP work is pending.
