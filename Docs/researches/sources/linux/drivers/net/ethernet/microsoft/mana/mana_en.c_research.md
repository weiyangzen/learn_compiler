# Research: sources/linux/drivers/net/ethernet/microsoft/mana/mana_en.c

## Purpose
`mana_en.c` is the primary Linux Ethernet implementation for the Microsoft Azure Network Adapter. It owns netdev probe/remove, vPort setup, Tx/Rx queue creation, NAPI polling, DMA mapping, RSS steering, MTU and queue reconfiguration, statistics queries, XDP handoff, debugfs queue dumps, and auxiliary-device exposure for Ethernet and RDMA consumers.

## Important APIs/data structures
The Linux-facing callback surfaces are `mana_devops`, `mana_open()`, `mana_close()`, `mana_start_xmit()`, `mana_change_mtu()`, `mana_get_stats64()`, `mana_select_queue()`, and `mana_tx_timeout()`. Probe and lifetime entry points include `mana_probe()`, `mana_remove()`, `mana_rdma_probe()`, and `mana_rdma_remove()`.

Important exported helpers include `mana_cfg_vport()`, `mana_uncfg_vport()`, `mana_create_wq_obj()`, `mana_destroy_wq_obj()`, `mana_disable_vport_rx()`, `mana_config_rss()`, `mana_query_link_cfg()`, `mana_set_bw_clamp()`, `mana_pre_alloc_rxbufs()`, `mana_pre_dealloc_rxbufs()`, and `mana_get_primary_netdev()`.

The central runtime objects are `struct mana_context`, `struct mana_port_context`, `struct mana_tx_qp`, `struct mana_txq`, `struct mana_rxq`, `struct mana_cq`, `struct mana_recv_buf_oob`, and `struct mana_tx_package`. They wrap GDMA queues, MANA object handles, per-port RSS tables, per-queue stats, NAPI instances, page pools, pending SKBs, and hardware command state.

## Control flow
Device probe registers the GDMA device, allocates `struct mana_context`, creates event queues, queries adapter/vPort limits, creates a per-port reset workqueue, probes each vPort into a netdev, registers the Ethernet auxiliary device, and starts periodic GF stats polling. Per-port probe allocates a multi-queue netdev, initializes port context, queries vPort configuration, allocates the RSS indirection and RX object tables, fills feature flags, and registers the netdev.

Interface open calls `mana_alloc_queues()`, which registers/configures the vPort, creates Tx queues, sets real Tx queue count, creates Rx queues, sets real Rx queue count, initializes RSS, enables RX steering, optionally registers PF filters, and wires XDP channel state. Close and detach clear `port_is_up`, disable Tx queues, drain pending Tx completions, disable vPort RX, fence RQs, destroy Rx/Tx queues, unconfigure the vPort, and clean debugfs/context state depending on whether the detach is for close or reconfiguration.

Transmit starts in `mana_start_xmit()`. The driver validates port state, ensures headroom, decides short or long OOB format, handles VLAN tag insertion, prepares checksum or TSO metadata, maps the skb linear area and fragments into GDMA SGEs, queues the skb on `pending_skbs`, posts a GDMA work request, stops the netdev queue if SQ space is low, rings the doorbell, and updates per-queue counters. Tx completions are polled by NAPI through `mana_poll_tx_cq()`, which validates CQEs, unmaps DMA, consumes SKBs, advances the GDMA SQ tail, and wakes stopped queues when space returns.

Receive queue creation sizes buffers from MTU and XDP state, creates a page pool, fills RQ WQEs, creates GDMA RQ/CQ objects, registers XDP RXQ metadata, posts all receive WQEs, and arms the CQ. Rx completion polling validates CQEs, handles truncation and fence completions, refills each consumed buffer before building the skb, runs XDP, marks page-pool recycling when applicable, applies checksum, hash, VLAN, and queue metadata, and delivers packets through GRO or XDP Tx/redirect paths.

Reconfiguration paths for MTU, channels, and ring parameters pre-allocate replacement RX buffers before detach, update the requested parameter, then attach with the new configuration. If attach fails, the old parameter is restored where possible.

## Dependencies
This file depends on MANA/GDMA definitions from `<net/mana/mana.h>`, `<net/mana/mana_auxiliary.h>`, and `<net/mana/hw_channel.h>`. It calls GDMA queue allocation, posting, CQ polling, doorbell, request/response, and device registration helpers throughout.

Linux subsystem dependencies include netdev registration and queue APIs, NAPI, DMA mapping, page pool, XDP, GRO, VLAN acceleration, checksum offload helpers, debugfs, auxiliary bus, workqueues, RTNL locking, PCI FLR, IDA allocation, and u64 stats synchronization.

## Integration points
`mana_devops` integrates with the networking stack for open/stop/transmit/MTU/stats/queue selection/feature checks. `mana_ethtool_ops` is assigned during port probe and is implemented in the companion ethtool file. XDP integration is delegated through `mana_xdp_get()`, `mana_run_xdp()`, `mana_xdp_tx()`, and `mana_chn_setxdp()`.

The firmware/control-plane integration uses `mana_send_request()` and typed MANA command structures for device config, vPort config, Tx/Rx steering, WQ object creation, GF stats, PHY stats, link config, and bandwidth clamp operations. RDMA integration is explicit through exported vPort and WQ object helpers, plus auxiliary devices named `eth` and `rdma`.

## Risks
The highest-risk areas are queue lifetime and DMA ownership. The code relies on strict ordering between `port_is_up`, netdev queue state, NAPI disable, pending skb drains, GDMA tail advancement, and RQ fencing. Missing a barrier or cleanup step can leak DMA mappings, reawaken a dead queue, or free queue memory while completions are still possible.

Buffer sizing is sensitive to MTU, XDP, page-pool fragmentation, headroom, and pre-allocation reuse. Incorrect `datasize`, `alloc_size`, `headroom`, or `frag_count` can corrupt receive data, break skb truesize accounting, or produce invalid DMA sync/unmap behavior.

Firmware command handling validates message type, version, size, activity id, and status. Relaxing those checks risks accepting mismatched control responses. Reconfiguration paths must also preserve old MTU, queue count, RSS table, and ring size values on attach failure.

## Test/build signals
Build signals include successful compilation with current netdev, NAPI, XDP, page-pool, auxiliary-bus, debugfs, PCI, and GDMA APIs, plus exported symbol namespace checks for `NET_MANA`.

Runtime signals include probe/remove, suspend/resume through `mana_remove()` and `mana_probe(..., resuming)`, link-change work, interface up/down, multi-queue Tx/Rx traffic, checksum and TSO offloads, VLAN Tx/Rx, RSS configuration, MTU changes, channel and ring changes, XDP pass/drop/redirect/Tx, Tx timeout recovery, PF filter registration, RDMA auxiliary add/remove, GF stats polling, and clean debugfs removal.
