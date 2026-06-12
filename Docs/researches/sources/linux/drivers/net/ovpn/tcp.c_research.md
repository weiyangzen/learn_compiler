# Research: sources/linux/drivers/net/ovpn/tcp.c

## Purpose
This file implements OpenVPN-over-TCP socket takeover, stream framing/parsing, userspace control packet passthrough, kernel DATA_V2 receive, deferred transmit, and callback restoration.

## Important APIs/Data Structures
- `ovpn_tcp_init()` builds TCP proto/proto_ops wrappers.
- `ovpn_tcp_socket_attach()`, `ovpn_tcp_socket_detach()`, and `ovpn_tcp_socket_wait_finish()` own TCP encapsulation lifecycle.
- `ovpn_tcp_send_skb()` prepends the 16-bit OpenVPN TCP length and sends or queues skbs.
- `ovpn_tcp_tx_work()` drains deferred output when socket write space returns.
- Internal strparser callbacks `ovpn_tcp_parse()` and `ovpn_tcp_rcv()` frame and classify stream packets.

## Control Flow
Attach requires an unowned established TCP socket, installs `sk_user_data`, initializes strparser and queues, saves original callbacks/proto/ops, and swaps in ovpn callbacks. Receive parsing reads a two-byte length, extracts a packet skb, drops DATA_V1, delivers DATA_V2 into `ovpn_recv()`, and queues non-DATA_V2 packets for userspace `recvmsg()`. Send paths prepend the length header and either send immediately under socket lock or queue when owned by userspace. Write-space and release callbacks schedule or drain deferred output. Close and parse errors delete the peer with transport reasons.

## Dependencies
It depends on TCP core proto/proto_ops, strparser, skb send helpers, phylink-like callback replacement patterns, local peer/socket/skb/proto/I/O APIs, and workqueues.

## Integration Points
`socket.c` calls attach/detach/wait functions. Peer deletion is triggered from TCP transport errors and disconnects. Userspace keeps the original socket fd and sees non-DATA_V2 stream packets through the overridden `recvmsg()`.

## Risks
This path is callback- and lifetime-sensitive: original proto/ops must be restored, `sk_user_data` must be RCU-safe, and work items must finish before freeing peer/socket state. Queue limits rely on `net_hotdata.max_backlog`. The source snapshot shows duplicated lines in a few spots, making compile validation critical.

## Test/Build Signals
Signals include established-socket attach, non-established rejection, DATA_V2 receive into ovpn, DATA_V1 drop, control packet userspace receive, send while user owns the socket, write-space drain, close-triggered peer deletion, and clean detach restoring socket operations.
