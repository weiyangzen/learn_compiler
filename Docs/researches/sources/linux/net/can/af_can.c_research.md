# Research: sources/linux/net/can/af_can.c

## Purpose
`af_can.c` is the PF_CAN core. It registers the CAN protocol family, dispatches incoming CAN/CAN FD/CAN XL sk_buffs to protocol receivers, exposes protocol registration for modules, and provides the common `can_send()` transmit helper used by higher CAN protocols.

## Important APIs/data structures
- `can_send(struct sk_buff *skb, int loop)` validates CAN skb shape, device type, MTU, and link state, configures protocol and loopback semantics, then queues the skb through `dev_queue_xmit()`.
- `can_rx_register()` and `can_rx_unregister()` manage receive subscriptions, represented by `struct receiver`, across per-device lists and the all-devices list.
- `can_proto_register()` and `can_proto_unregister()` publish protocol implementations in the RCU-protected `proto_tab[CAN_NPROTO]`.
- `can_create()` is the PF_CAN socket factory; it module-loads `can-proto-%d` if needed and allocates sockets from the selected `struct can_proto`.
- Packet entry points `can_rcv()`, `canfd_rcv()`, and `canxl_rcv()` validate incoming sk_buffs before common dispatch.

## Control flow
Module init creates the receiver cache, initializes per-net CAN storage, registers `PF_CAN`, and adds packet handlers for `ETH_P_CAN`, `ETH_P_CANFD`, and `ETH_P_CANXL`. Socket creation resolves a `can_proto`, checks the socket type, allocates a protocol-owned sock, and calls its `init`.

On transmit, `can_send()` classifies the frame, rejects invalid device or frame state, prepares loopback metadata, optionally clones for software loopback, and sends through the netdevice queue. On receive, the packet handler calls `can_receive()`, which assigns a unique skb id, runs filters for all-devices and then the ingress device, updates stats, and consumes the original skb.

## Dependencies
This file depends on Linux networking, CAN core headers, CAN skb extensions, per-net CAN namespace fields, and `af_can.h` for receiver/stat structs. It calls proc/stat hooks declared in `af_can.h` and expects CAN netdevices to provide `can_ml_priv` receive-list storage.

## Integration points
Transport modules such as BCM, ISO-TP, J1939, RAW, and gateway code use `can_proto_register()`, `can_send()`, and `can_rx_register()` as their main PF_CAN integration surface. Netdevice drivers feed this core through packet handlers, while per-network-namespace setup provides shared receive lists and statistics.

## Risks
Receive list correctness depends on the exact same normalized `(can_id, mask, func, data)` tuple being used for unregister. RCU lifetime is central: callbacks may still run while unregister waits for deferred freeing. `can_send()` owns and frees invalid sk_buffs, so callers must not reuse them after error. Filter hashing and list selection optimize hot paths but increase the chance of subtle mismatch if mask normalization changes.

## Test/build signals
Build coverage requires PF_CAN core plus CAN skb/core headers and packet-type registration. Runtime signals include successful `PF_CAN` socket creation, protocol module autoload through `can-proto-%d`, loopback delivery, receive filter hit counters, and rejection of malformed CAN/CAN FD/CAN XL sk_buffs.
