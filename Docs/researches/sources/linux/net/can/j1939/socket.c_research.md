# Research: sources/linux/net/can/j1939/socket.c

## Purpose
`socket.c` implements the userspace socket interface for PF_CAN J1939. It handles bind/connect, filtering, send/receive message paths, error queue reporting, socket options, queued transport sessions, and netdevice event cleanup.

## Important APIs/data structures
- `j1939_ops` provides protocol operations for release, bind, connect, getname, poll, sockopts, sendmsg, and recvmsg.
- `j1939_proto` and `j1939_can_proto` register the socket type as `CAN_J1939` `SOCK_DGRAM`.
- `j1939_sk_recv()` and `j1939_sk_recv_match()` deliver or test incoming J1939 sk_buffs against bound sockets.
- `j1939_sk_sendmsg()` validates socket state and delegates segmented sending to `j1939_sk_send_loop()`.
- `j1939_sk_errqueue()` and `__j1939_sk_errqueue()` create timestamping/local error notifications with optional stats.
- `j1939_sk_netdev_event_netdown()` and `j1939_sk_netdev_event_unregister()` clean up sockets on device events.

## Control flow
Socket init clears private fields, sets defaults, initializes locks/lists, marks the socket RCU-free, and installs a custom destructor. Bind validates the address, starts per-device J1939 state if needed, records source name/address and optional PGN filter, increments local ECU accounting, and links the socket into `priv->j1939_socks`. Connect records the destination name/address and default PGN after enforcing same-interface and broadcast permissions.

Receive delivery iterates bound sockets under the J1939 socket-list lock. Each socket checks destination, connected source, PGN, and user filters; matching sk_buffs are cloned, annotated with message flags, and queued to the socket. Send validates bind/source/destination rules, allocates J1939 sk_buffs with control-block metadata, creates or extends transport sessions through `j1939_tp_send()`, queues sessions per socket, and activates non-conflicting sessions.

## Dependencies
This file depends on `j1939-priv.h`, PF_CAN skb helpers, CAN J1939 uapi options and filters, socket error queue infrastructure, netdevice lookup through `main.c`, ECU local accounting from `bus.c`, and transport/session functions from `transport.c`.

## Integration points
It is the public socket boundary for the J1939 module. It integrates with `main.c` for netdevice lifetime and send/receive, `bus.c` for local ECU accounting, address metadata from `address-claim.c`, and transport session APIs for multi-packet traffic.

## Risks
The socket lifecycle intentionally defers final `j1939_priv_put()` through an RCU-aware destructor, so release and netdevice unregister paths must not double-drop references. Session queue activation depends on pending counters and transport callbacks. Filtering mixes name, address, PGN, broadcast permission, and connected state, making edge cases around `J1939_NO_ADDR` and PDU1 PGNs important. The send priority sockopt requires capability checks for high-priority traffic.

## Test/build signals
Runtime signals include bind/connect validation, SO_J1939 filter/promisc/errqueue/send-priority behavior, receive delivery with destination and PGN filters, MSG_ERRQUEUE notifications for transport events, segmented send queuing, socket release waiting for pending sk_buffs, and netdevice down/unregister error propagation.
