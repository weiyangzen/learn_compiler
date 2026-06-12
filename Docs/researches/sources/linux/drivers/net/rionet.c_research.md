# Research: sources/linux/drivers/net/rionet.c

## Purpose
`rionet.c` implements an Ethernet-like network driver over RapidIO messaging services. It creates one netdev per RapidIO master port, discovers capable RapidIO peers, uses doorbells for join/leave membership, and sends/receives Ethernet frames through RapidIO inbound and outbound mailboxes.

## Important APIs/Data Structures
- `struct rionet_private` is the netdev private state with RapidIO mport, RX/TX skb rings, slots, counters, locks, message level, and open flag.
- `struct rionet_peer` links a RapidIO device and outbound doorbell resource.
- `struct rionet_net nets[RIONET_MAX_NETS]` stores per-mport netdev, peer list, active peer array, and active count.
- `rionet_netdev_ops` provides open, stop, start_xmit, address validation, and MAC setting.
- `rionet_ethtool_ops` exposes driver info, message level, and link status.
- `rionet_interface` and `rio_mport_interface` integrate with RapidIO bus and mport device lifecycles.

## Control Flow
Late init registers a reboot notifier, a class interface for mport removal, and a RapidIO subsystem interface for devices. When a RapidIO device appears, `rionet_add_dev()` creates and registers a netdev for the mport if needed, then adds capable remote devices to the peer list and requests outbound doorbells. Opening the netdev requests inbound doorbells, inbound mailbox, and outbound mailbox, fills the RX ring, starts the queue, and sends join doorbells to peers. Doorbell events mark peers active or inactive. Transmit sends multicast frames to all active peers and unicast frames to the peer encoded in the destination MAC. Inbound mailbox events clean received messages, turn them into Ethernet packets, and refill buffers. Outbound mailbox events free transmitted skbs and wake the queue. Close sends leave doorbells, clears active peers, releases doorbell/mailbox resources, and frees RX skbs.

## Dependencies
The driver depends on RapidIO core APIs, netdevice and Ethernet helpers, skb allocation/freeing, ethtool, reboot notifiers, and Kconfig-provided ring sizes.

## Integration Points
RapidIO devices must advertise data message and doorbell source/destination operations. The netdev MAC format embeds the local RapidIO destination ID in the last two bytes after a fixed prefix. Network stack TX/RX integrates through `ndo_start_xmit()` and `__netif_rx()`.

## Risks
Ring sizes are compile-time values and TX ring handling assumes power-of-two masking for `tx_slot` and `ack_slot`. Multicast transmit reuses the same skb with manual refcounting and must match completion frees. Active peer indexing uses RapidIO destination IDs into an array sized by route entries. Removal, shutdown, and close all manipulate active peers and doorbell resources, so lifecycle ordering is delicate.

## Test/Build Signals
Build requires RapidIO and configured RIONET ring sizes. Runtime signals include netdev registration log with `rionet` version and MAC, successful mailbox/doorbell requests on open, join/leave doorbell traffic, TX/RX packet counters increasing, ethtool driver info, and cleanup on RapidIO device or mport removal.
