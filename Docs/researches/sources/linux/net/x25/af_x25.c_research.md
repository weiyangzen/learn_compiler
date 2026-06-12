# Research: sources/linux/net/x25/af_x25.c

## Purpose

`af_x25.c` is the AF_X25 socket-family core. It registers the protocol, owns socket creation, bind/listen/connect/accept/release, send/receive, socket options and ioctls, incoming call setup, address conversion, netdevice events, and module init/exit.

## Important APIs/Data Structures

- Global sysctl defaults define T20, T21, T22, T23, T2, and forwarding state.
- `x25_list` and `x25_list_lock` track active sockets.
- `x25_proto`, `x25_family_ops`, and `x25_proto_ops` integrate with the socket layer.
- `x25_packet_type` receives `ETH_P_X25` frames via `x25_lapb_receive_frame()`.
- Address helpers `x25_parse_address_block()`, `x25_addr_ntoa()`, and `x25_addr_aton()` convert BCD X.25 addresses.
- `x25_rx_call_request()` creates accepted child sockets for incoming calls.

## Control Flow

Module init registers the protocol, socket family, packet handler, netdevice notifier, sysctl table, and proc entries. Socket creation initializes timers, queues, default facilities, and state. `connect()` validates the destination, finds a route and neighbour, allocates an LCI, sends `X25_CALL_REQUEST`, starts heartbeat/T21, and optionally waits for establishment. Incoming `CALL_REQUEST` frames are parsed, matched to a listener by address and call-user-data, optionally forwarded, negotiated for facilities, and queued as accepted children. `sendmsg()` builds X.25 data or interrupt frames and passes normal data to `x25_output()`. `recvmsg()` dequeues complete packets or interrupt data and optionally prepends Q-bit state.

## Dependencies

The file depends on the Linux socket core, sk_buffs, timers, netdevice notifiers, packet handlers, route/neighbour helpers, facilities negotiation, state machine receive processing, output fragmentation, sysctl/proc helpers, and compat ioctl support.

## Integration Points

It is the central integration point for AF_X25 user APIs, `ETH_P_X25` device receive, route and subscription ioctls, X.25 proc/sysctl setup, and neighbour teardown. Other X.25 files call back into `x25_find_socket()`, `x25_rx_call_request()`, `x25_kill_by_neigh()`, and address helpers.

## Risks

The code is single-namespace for X.25 operation and rejects non-`init_net` usage. LCI allocation scans linearly and can fail after 4095 circuits. Socket lifetime uses timers and reference counts, so delayed destroy and unaccepted child sockets are sensitive to queue cleanup. User ioctls validate many legacy structures manually, which makes bounds and state checks important.

## Test/Build Signals

Signals include successful `AF_X25` socket creation for `SOCK_SEQPACKET`, route and subscription ioctls under `CAP_NET_ADMIN`, connect/listen/accept flows, `ETH_P_X25` packet receive, module load message, proc/sysctl registration, and compat ioctl coverage when `CONFIG_COMPAT` is enabled.
