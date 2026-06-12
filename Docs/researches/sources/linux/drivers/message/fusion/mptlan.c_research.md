# Research: sources/linux/drivers/message/fusion/mptlan.c

## Purpose

`mptlan.c` implements IP-over-Fibre-Channel LAN support for Fusion MPT adapters. It registers an FC-style Linux `net_device` for IOC ports that advertise the LAN protocol, posts receive buckets to firmware, sends outbound sk_buffs as `MPI_FUNCTION_LAN_SEND` messages, consumes turbo and normal LAN replies, manages transmit/receive DMA contexts, and handles reset-driven bucket recovery.

## Important APIs and Data Structures

- `struct BufferControl` tracks an skb, DMA address, and length for one transmit or receive context.
- `struct mpt_lan_priv` is netdev-private state: adapter pointer, IOC port number, posted bucket counters, free tx/rx context stacks, `BufferControl` arrays, queue limits, totals, delayed receive-post work, and the owning netdev.
- `struct mpt_lan_ohdr` models the FC-over-LAN outer header used by `mpt_lan_type_trans()`.
- `lan_reply()` is the MPT callback for normal and turbo LAN replies.
- `mpt_lan_open()` allocates context arrays, resets firmware LAN state, posts receive buckets, registers event handling, and starts the netdev queue.
- `mpt_lan_close()` deregisters events, stops the queue, sends LAN reset, waits briefly for buckets, unmaps/frees outstanding receive and send skbs, and frees context arrays.
- `mpt_lan_sdu_send()` is `.ndo_start_xmit`; it builds a LAN send request with transaction context and a 64-bit simple SGE.
- `mpt_lan_post_receive_buckets()` allocates/reuses receive skbs, maps them for DMA, builds `MPI_FUNCTION_LAN_RECEIVE` requests containing transaction/simple SGE pairs, and tracks posted bucket count.
- `mpt_lan_receive_post_turbo()` and `mpt_lan_receive_post_reply()` return receive contexts, handle copybreak or direct skb delivery, update counters, and feed packets to `netif_rx()`.
- `mpt_lan_send_turbo()` and `mpt_lan_send_reply()` complete transmit contexts, update stats, unmap DMA, free skbs, and wake the netdev queue.

## Control Flow

Module init registers the LAN reply callback with the MPT base, registers an IOC reset handler, and registers a base-level device driver. Probe scans IOC ports and only registers a netdev for the first port with `MPI_PORTFACTS_PROTOCOL_LAN`. Device registration allocates an FC netdev, initializes private state and delayed work, derives the hardware address from LAN Page 1, clamps bucket and tx limits, installs netdev ops, sets MTU bounds, and calls `register_netdev()`.

Open first sends `MPI_FUNCTION_LAN_RESET`, then allocates transmit and receive free-context stacks and `BufferControl` arrays. It posts initial receive buckets and starts the netif queue.

Transmit takes a tx context under `txfidx_lock`, obtains an MPT request frame, maps the skb payload after adjusting the MAC header, stores DMA state in `SendCtl[ctx]`, fills `LANSendRequest_t`, writes transaction details from the destination MAC, appends a 64-bit simple SGE, and submits through `mpt_put_msg_frame()`. Completion arrives through either turbo send replies or normal `LANSendReply_t`, returns contexts to the free stack, updates stats, frees skbs, and wakes the queue.

Receive posting computes how many buckets firmware lacks, groups as many transaction/simple SGE pairs as fit in one request frame, allocates or reuses skbs sized by MTU plus FC header allowance, maps them for DMA, assigns bucket contexts, and submits LAN receive messages. Receive completion can be a turbo single-packet reply or a normal reply with one or more bucket contexts. Small packets are copied into fresh skbs; larger single-bucket packets reuse the DMA skb; multi-bucket packets are concatenated into a new skb. Contexts are returned, bucket counts are decremented, and low-water marks schedule more posting work.

IOC reset handling stops the queue and rebuilds the receive free-context stack before reset, then reposts buckets and wakes the queue after reset.

## Dependencies

The driver depends on `mptlan.h`, which brings in Linux netdevice, FC device helpers, skbuff, workqueue, DMA, and `mptbase.h`. It depends on MPI LAN message definitions from the base MPI includes and the base driver for callback/reset/event/device-driver registration and message-frame APIs. Linux networking provides `alloc_fcdev()`, `register_netdev()`, `netif_*`, `netif_rx()`, skb allocation/freeing, and per-device stats.

## Integration Points

- MPT base calls `lan_reply()` for LAN callback context replies and calls reset/event handlers registered by this module.
- The adapter's `ioc->netdev` links one registered netdev back into the MPT adapter.
- Firmware LAN Page 1 supplies the FC MAC address; Port Facts supply LAN protocol support and bucket limits.
- The Linux netdev layer invokes open, stop, start_xmit, and tx_timeout handlers.
- Delayed work schedules receive bucket reposting outside interrupt context.

## Risks

- Receive bucket accounting must stay aligned between driver and firmware. The driver detects large mismatches with `BucketsRemaining` and issues LAN reset plus reposting.
- The tx/rx free-context stacks are manually indexed; off-by-one errors can corrupt context reuse.
- DMA map/unmap ownership differs between copybreak, direct receive, multi-bucket receive, canceled buckets, close, and reset flows.
- `lan_reply()` handles turbo replies with `mf == NULL`; returning a free-frame indication there would be invalid, and the code explicitly avoids that for send turbo replies.
- The driver registers event handling on open and deregisters on close using the shared `LanCtx`, so multiple devices would be problematic; probe returns after the first LAN port.
- Snapshot anomalies include duplicated assignments and a duplicated argument in one `dma_sync_single_for_cpu()` call, which are important for build/parser research.

## Test and Build Signals

- Build requires Fusion MPT LAN support, FC netdevice helpers, and MPI LAN definitions.
- Probe signals include printing protocol flags, registering the FC netdev, and showing the derived LAN address.
- Runtime smoke tests should open/close the interface, post buckets, send traffic, receive turbo and normal replies, and observe rx/tx stats changing.
- Reset tests should verify queue stop/wake behavior, bucket stack rebuilding, and repost after post-reset notification.
- Stress tests should cover low bucket thresholds, tx context exhaustion, request-frame exhaustion, small-packet copybreak, multi-bucket receive, and close with outstanding DMA buffers.
