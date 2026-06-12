# Research: sources/linux/net/can/j1939/main.c

## Purpose
`main.c` is the J1939 core bridge between PF_CAN frames and the J1939 stack. It registers the J1939 socket protocol, manages per-CAN-netdevice `j1939_priv` state, decodes/encodes CAN identifiers, and handles netdevice lifecycle events.

## Important APIs/data structures
- `j1939_can_recv()` is the PF_CAN receive callback for all J1939 extended CAN frames on a netdevice.
- `j1939_netdev_start()` and `j1939_netdev_stop()` create, reference, register, unregister, and tear down `struct j1939_priv`.
- `j1939_send_one()` converts a J1939 skb payload/control block back into a Classical CAN frame and calls `can_send()`.
- `j1939_priv_get()`/`j1939_priv_put()` manage per-device J1939 lifetime.
- `j1939_netdev_notify()` handles `NETDEV_DOWN` and `NETDEV_UNREGISTER`.

## Control flow
Module init registers the netdevice notifier, then registers the `CAN_J1939` protocol. A socket bind calls `j1939_netdev_start()`, which creates or reuses per-device state, initializes transport and socket lists, stores it in `can_ml_priv`, and registers `j1939_can_recv()` with PF_CAN.

On receive, `j1939_can_recv()` clones the skb, strips the CAN header, decodes priority, PGN, source and destination addresses, marks local source/destination flags, runs address-claim resolution, gives transport the first chance to consume the frame, then delivers simple frames to sockets. On transmit, `j1939_send_one()` normalizes PGN and priority, calls address-claim fixup, pushes a CAN header, pads payload to 8 bytes, constructs the extended CAN ID, and sends through PF_CAN.

## Dependencies
The file depends on CAN skb/core helpers, `can_ml_priv` storage, `can_rx_register()`, `can_rx_unregister()`, `can_send()`, and all J1939 internals declared in `j1939-priv.h`.

## Integration points
It is the central integration point for `socket.c`, `address-claim.c`, `bus.c`, and transport code. It publishes `j1939_can_proto` through `can_proto_register()` and stores `j1939_priv` in the CAN mid-layer private data attached to each netdevice.

## Risks
Per-device state uses two krefs (`kref` and `rx_kref`) plus a global mutex; teardown ordering is delicate. Receive processing assumes Classical CAN frames and clones before modifying data pointers. Netdevice down/unregister must cancel active sessions, notify sockets, unmap ECUs, and unregister PF_CAN filters without racing socket destruction.

## Test/build signals
Runtime signals include successful `CAN_J1939` protocol registration, PF_CAN filter registration for extended non-RTR frames, correct PGN normalization for PDU1 frames, local echo receive processing, and netdevice down/unregister reporting errors to sockets.
