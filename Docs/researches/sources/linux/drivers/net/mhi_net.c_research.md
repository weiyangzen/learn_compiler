# Research: sources/linux/drivers/net/mhi_net.c

## Purpose
Raw-IP network driver over MHI channels. It exposes MHI data channels as point-to-point `net_device` interfaces and moves SKBs between the Linux network stack and MHI transfer rings.

## Important APIs/Data Structures
`struct mhi_net_dev` stores the `mhi_device`, `net_device`, RX aggregation state, delayed RX refill work, queue size, MRU, stats, and message flag. `struct mhi_net_stats` uses `u64_stats_t` plus sync protection for 64-bit stats. Netdevice operations are `mhi_ndo_open()`, `mhi_ndo_stop()`, `mhi_ndo_xmit()`, and `mhi_ndo_get_stats64()`. MHI callbacks are `mhi_net_dl_callback()` and `mhi_net_ul_callback()`.

## Control Flow
Probe allocates a raw-IP netdevice using the channel-specific name, sets device linkage, prepares MHI channels, records RX descriptor capacity, and registers the netdevice. Open schedules RX refill work, marks carrier on, and starts the TX queue. TX queues the skb to the MHI UL channel and stops the queue if the ring becomes full. DL callbacks handle completed RX buffers, reaggregate `-EOVERFLOW` fragments using `frag_list`, infer IPv4/IPv6/MAP protocol from the first nibble, update stats, and inject packets with `__netif_rx()`. UL callbacks consume transmitted skbs, update stats, and wake the queue when descriptors free up. Remove unregisters the netdevice, unprepares MHI transfer, frees pending aggregate state, and releases the netdev.

## Dependencies
It depends on the MHI bus API, netdevice core, raw IP ARP type constants, SKB allocation/chaining, delayed work, and `u64_stats_sync`. Supported channel IDs are `IP_HW0` and `IP_SW0`.

## Integration Points
The MHI core calls probe/remove and UL/DL completion callbacks. The network stack sees predictable interface names `mhi_hwip%d` or `mhi_swip%d`. Out-of-band modem control, such as QMI, is expected to establish carrier semantics outside this driver; the driver simply marks carrier on when opened.

## Risks
Fragment reaggregation assumes split packets arrive in order and stores only one aggregate chain. RX protocol classification reads `skb->data[0]` after completion, so zero-length completions would be unsafe if delivered by the MHI layer. The default MTU is large and the MRU may be controller-provided, making mismatches visible as repeated `-EOVERFLOW` aggregation. TX errors free skbs and count drops, but the xmit path always returns `NETDEV_TX_OK`.

## Test/Build Signals
Build signals include successful MHI driver registration and ID table entries for `IP_HW0` and `IP_SW0`. Runtime signals include creation of `mhi_hwip*` or `mhi_swip*`, RX refill queueing, queue stop/wake behavior on descriptor pressure, stats updates via `ip -s link`, warnings for fragmented packets, and clean channel unprepare on device removal.
