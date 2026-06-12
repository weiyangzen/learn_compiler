# Research: sources/linux/include/linux/can/core.h

## Purpose
Declares the PF_CAN core interface used by CAN protocol modules to register protocols, receive filters, and send CAN sk_buffs.

## Important APIs/Data Structures
`struct can_proto` describes a CAN socket protocol by socket type, protocol number, proto ops, and `struct proto`. APIs include `can_proto_register()`, `can_proto_unregister()`, `can_rx_register()`, `can_rx_unregister()`, `can_send()`, `can_set_skb_uid()`, and `can_sock_destruct()`.

## Control Flow
Protocol modules register a `can_proto`, install receive callbacks with CAN ID/mask filters, receive matching SKBs through callbacks, send SKBs through `can_send()`, and unregister on module removal.

## Dependencies
Includes CAN, skbuff, and netdevice headers.

## Integration Points
Central to SocketCAN protocol modules and the AF_CAN network-layer receive/transmit path.

## Risks
Receive filter masks must be correct to avoid missed or excessive delivery. Unregister must match callback and data pointers to prevent stale callbacks.

## Test/Build Signals
Tests should cover protocol registration, receive filter matching for specific and wildcard devices, loopback send behavior, UID setting, and module unload cleanup.
