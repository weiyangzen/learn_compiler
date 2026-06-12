# Research: sources/linux/drivers/net/ntb_netdev.c

## Purpose
This file implements an Ethernet netdevice over NTB transport queue pairs. It creates a netdev for an NTB client device, maps TX/RX to NTB transport queues, manages carrier from queue link state, and supports dynamic queue count through ethtool channels.

## Important APIs/Data Structures
`struct ntb_netdev` stores PCI/client device pointers, netdev pointer, queue count, and queue array. `struct ntb_netdev_queue` stores the parent pointer, NTB transport QP, TX reaper timer, and queue id. `ntb_netdev_handlers` provides TX, RX, and link event callbacks to NTB transport. `ntb_netdev_ops` and `ntb_ethtool_ops` define netdevice and ethtool behavior.

## Control Flow
Probe allocates an Ethernet netdev and queue array, creates default NTB queue pairs, sets real queue counts, derives MTU from transport max size, registers the netdev, and stores driver data. Opening fills each RX queue with skbs, initializes TX timers, stops queues/carrier, and brings NTB links up. RX callbacks convert completed buffers into Ethernet skbs, update stats, and enqueue replacement buffers. TX checks free descriptors, stops queues when low, submits the skb to NTB transport, and wakes queues from completion or timer when resources return. Close stops queues, brings links down, drains RX buffers, and deletes timers.

MTU changes stop links and, when increasing MTU, replace posted RX buffers with larger ones before bringing links back up. Ettool channel changes create or destroy QPs and adjust real queue counts, including rollback on errors.

## Dependencies
The driver depends on NTB and NTB transport APIs, PCI device information, Ethernet netdevice helpers, timers, ethtool channels/link settings, skb allocation, and module/client registration.

## Integration Points
The module registers an NTB transport client and client device at late init. NTB transport calls probe/remove and queue handlers. Userspace interacts through normal netdev operations and ethtool channel/MTU settings.

## Risks
Queue stop/wake relies on descriptor thresholds and memory barriers around `ntb_transport_tx_free_entry`. MTU increase can leave the device inoperable if replacement RX buffer allocation fails after links are down. Dynamic channel changes must roll back partially created QPs and timers. The TX error path returns `NETDEV_TX_BUSY`, requiring the stack to retry while stats reflect drops/errors.

## Test/Build Signals
Build coverage requires NTB transport support. Runtime tests should probe with at least one QP, open/close link, pass traffic, exhaust TX descriptors, change MTU up/down, increase/decrease channel counts while running and stopped, simulate link events, and remove the client while queues are active.
