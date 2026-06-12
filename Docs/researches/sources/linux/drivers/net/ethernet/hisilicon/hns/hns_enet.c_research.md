# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_enet.c

## Purpose
`hns_enet.c` is the platform netdev driver for Hisilicon HNS Ethernet. It handles probe/remove, AE handle acquisition, PHY setup, netdev operations, TX/RX descriptor processing, DMA mapping, NAPI polling, IRQ setup, link maintenance, reset/reinit, MTU changes, feature gating, address filtering, stats, and module registration.

## Important APIs/Data Structures
The main exported functions are `hns_nic_net_xmit_hw()`, `hns_nic_net_reset()`, `hns_nic_net_reinit()`, and `hns_nic_init_phy()`. The file defines `hns_nic_netdev_ops`, platform match tables, and `hns_nic_dev_driver`. Runtime state lives in `struct hns_nic_priv`, `struct hns_nic_ring_data`, `struct hnae_handle`, `struct hnae_queue`, and `struct hnae_ring`. Version-specific behavior is abstracted through `struct hns_nic_ops` callbacks for descriptor fill, TX stop checks, and RX descriptor buffer-count decoding.

## Control Flow
Probe allocates a multiqueue netdev, reads OF/ACPI AE references and port IDs, initializes MAC address/features/MTU limits, sets netdev and ethtool ops, initializes service timer/work, and tries to acquire an AE handle. If the AE is not ready, it registers a notifier. On successful AE acquisition, it initializes PHY, ring data/NAPI objects, selects v1/v2 descriptor ops, and registers the netdev. Open sets real queue counts and calls `hns_nic_net_up()`, which requests IRQs, opens all rings, sets MAC address, starts AE hardware, starts PHY, and schedules service work. Stop/down stops queues/carrier/PHY/AE, closes rings, and clears TX buffers.

TX flow maps the skb head and frags to DMA, fills v1/v2 descriptors, handles GSO/TSO splitting on v2, updates software stats, and submits queue descriptors through `hnae_queue_xmit()`. RX flow polls FBD count, builds skb data from one or more descriptors, recycles pages when safe, validates descriptor flags, marks checksum offload when reliable, passes packets to GRO, and replenishes buffers. Service work handles reset requests, link updates, LED status, and stats refresh.

## Dependencies
The file depends on Linux netdev, PHY, IRQ, DMA, timer, workqueue, skb, VLAN, IP, and platform APIs. It includes `hnae.h`, `hns_enet.h`, and `hns_dsaf_mac.h`. Hardware operations are indirect through `hnae_handle->dev->ops`, including start/stop, adjust_link, set_mac_addr, get_status, set_mtu, RSS, coalescing, LED, stats, and ring IRQ toggling.

## Integration Points
This is the user-visible netdev endpoint for the older HNS stack. It integrates with DSAF/AE via `hnae_get_handle()`, with PHYLIB through `phy_connect_direct()`/`phy_attach_direct()`, with ethtool through `hns_ethtool_set_ops()`, with RCB rings via HNAE queue descriptors and IRQs, and with kernel networking through `net_device_ops`, NAPI, GRO, queue management, and rtnl reset paths.

## Risks
TX error unwinding must exactly unmap descriptors already filled; descriptor pointer rollback bugs can leak DMA mappings or free the wrong skb. RX buffer reuse depends on NUMA locality, page counts, buffer size, and page offsets; MTU transitions include a loopback-based workaround for fetched descriptors. v1/v2 descriptor formats differ substantially, so wrong `enet_ver` detection breaks checksum, TSO, and buffer-count handling. Reset/service state bits must prevent open/close/reset races. Probe has both OF and ACPI paths with old `port-id` compatibility remapping.

## Test/Build Signals
Build signals include successful platform-driver compilation with HNAE and DSAF headers. Runtime signals include successful probe and netdev registration, link up/down updates, TX/RX traffic over all queues, no DMA mapping errors, watchdog reset recovery, MTU changes across the 2048-buffer threshold, ethtool self-tests, correct TSO availability only on v2, and clean remove without lingering IRQs/NAPI/work.
