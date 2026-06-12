# Research: sources/linux/drivers/net/can/vxcan.c

## Purpose
Implements the virtual CAN tunnel rtnetlink link type `vxcan`. It creates paired CAN netdevices, often across network namespaces, and forwards CAN skbs from one endpoint to the peer while preserving CAN semantics and resetting CAN gateway hop metadata.

## Important APIs/data structures
`struct vxcan_priv` stores an RCU-protected peer `net_device` pointer. The registered `rtnl_link_ops` named `vxcan` defines peer creation, deletion, netns lookup, netlink policy, and private size. Netdevice operations include `vxcan_xmit()`, `vxcan_open()`, `vxcan_close()`, `vxcan_get_iflink()`, and `vxcan_change_mtu()`. `can_ml_priv` is stored after aligned `vxcan_priv` in the private area.

## Control flow
Module init registers the `vxcan` link kind. Newlink first parses optional peer attributes, creates and registers the peer device in the requested peer net namespace, configures it, then registers the requested device and cross-links their peer pointers with RCU. Open requires a peer and turns carrier on for both endpoints when the peer is already up. Close turns carrier off locally and on the peer if present.

Transmit validates the CAN skb, looks up the peer under RCU, timestamps the outgoing skb, clones it, forces a private CAN skb extension copy, resets `can_gw_hops`, assigns the peer device, marks the packet broadcast and checksum-unnecessary, then injects it with `netif_rx()`. On receive success it updates TX stats on the source and RX stats on the peer. Dellink clears both peer pointers and queues both netdevices for unregister.

## Dependencies
It depends on rtnetlink pair-link APIs, net namespaces, RCU netdev pointer access, SocketCAN skb validation and data-length helpers, CAN skb extensions, CAN multi-length support, ethtool timestamp info, and generic netdevice registration/unregistration helpers.

## Integration points
Userspace creates tunnel pairs with `ip link add vxcan0 type vxcan peer name vxcan1`, optionally placing the peer in another namespace. `ndo_get_iflink` reports the peer ifindex, and `get_link_net` reports the peer namespace for rtnetlink display. The CAN gateway path is considered through explicit reset of `can_gw_hops` after crossing to the peer.

## Risks
Peer pointers are RCU-protected and must be cleared before unregistering paired devices; mistakes could lead to use-after-free in TX. TX drops when the peer is absent or skb clone/extension allocation fails, but only some drop paths increment source drop stats. Carrier state depends on both endpoints and can appear down until both are up. MTU changes are blocked while running and must remain compatible with CAN, CAN FD, or CAN XL sizes on each endpoint independently.

## Test/build signals
Build signals include successful compilation of the `vxcan` rtnetlink module and availability of CAN skb extension APIs. Runtime signals include successful pair creation and deletion through rtnetlink, correct peer iflink and namespace reporting, carrier behavior when endpoints are opened and closed, cross-namespace CAN delivery, CAN gateway hop counter reset, MTU validation, TX/RX stat increments on successful peer delivery, and dropped TX stats when no peer exists.
