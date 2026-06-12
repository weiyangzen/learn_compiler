# Research: sources/linux/net/can/raw.c

## Purpose
Implements PF_CAN raw sockets (`CAN_RAW`) for direct user-space send and receive of Classical CAN, CAN FD, and CAN XL frames with filter, loopback, own-message, error-frame, and CAN XL VCID controls.

## Important APIs and Data Structures
`struct raw_sock` extends `struct sock` with bound device state, filter arrays, error mask, loopback flags, CAN FD/XL enable flags, VCID options, and per-CPU `struct uniqframe` duplicate-filter tracking. Socket operations are `raw_bind()`, `raw_setsockopt()`, `raw_getsockopt()`, `raw_sendmsg()`, `raw_recvmsg()`, and `raw_release()`. The module registers a `struct can_proto` for `SOCK_RAW` and `CAN_RAW`.

## Control Flow
Initialization installs a default receive-all filter and netdevice notifier entry. Binding validates the CAN interface, registers all filters through `can_rx_register()`, and swaps old registrations atomically under rtnl and socket locks. Receive callbacks filter own messages, frame family enablement, CAN XL VCID, and duplicate matches before cloning skb data into the socket receive queue. Send validates destination, read-only device state, frame size/content, interface capability, optional control messages, VCID handling, and calls `can_send()`.

## Dependencies
Uses CAN core filter registration, `can_send()`, CAN skb helpers, netdevice notifier APIs, rtnl locking, per-CPU allocation, and Linux datagram socket infrastructure.

## Integration Points
Registered at module init with `register_netdevice_notifier()` and `can_proto_register()`. User space reaches it through PF_CAN raw sockets and `SOL_CAN_RAW` options. Netdevice unregister/down events report `ENODEV` or `ENETDOWN` and unregister filters.

## Risks
Filter replacement must avoid losing old filters if new registration fails. Notifier release waits for `raw_busy_notifier`, so reentrancy and lock ordering are important. CAN XL VCID defaults deliberately drop tagged RX frames unless filtering is configured. Frame-size acceptance depends on both socket flags and device capabilities.

## Test/Build Signals
Builds as `can-proto-1`. Validate with bind/unbind, filter arrays including zero filters and join filters, error filters, loopback and own-message modes, CAN FD/XL capability checks, VCID TX/RX options, netdevice down/unregister notifications, and `MSG_ERRQUEUE`.
