# Research: sources/linux/drivers/net/ethernet/google/gve/gve_rx_dqo.c

## Purpose

This file implements the DQO receive datapath. It allocates DQO RX buffer and completion queues, posts buffers, consumes completion descriptors, handles page-pool/QPL/XSK backing, builds SKBs with optional header split and RSC, runs XDP and AF_XDP paths, attaches checksum/hash/timestamp metadata, recycles buffers, and reports work to NAPI.

## Important APIs and Data Structures

- Ring lifecycle: `gve_rx_alloc_ring_dqo`, `gve_rx_alloc_rings_dqo`, `gve_rx_free_ring_dqo`, `gve_rx_free_rings_dqo`, `gve_rx_start_ring_dqo`, `gve_rx_stop_ring_dqo`.
- Queue structures under `rx->dqo`: buffer queue, completion queue, buffer states, QPL pointer, page pool, header buffers, free/recycled/used lists.
- Posting: `gve_rx_post_buffers_dqo` and `gve_rx_write_doorbell_dqo`.
- Packet processing: `gve_rx_dqo`, `gve_rx_append_frags`, `gve_rx_complete_skb`, `gve_rx_complete_rsc`.
- Metadata helpers: `gve_rx_skb_csum`, `gve_rx_skb_hash`, `gve_rx_skb_hwtstamp`, `gve_xdp_rx_timestamp`.
- XDP/XSK helpers: `gve_xdp_tx_dqo`, `gve_xdp_done_dqo`, `gve_xsk_done_dqo`, `gve_rx_xsk_dqo`.
- Polling: `gve_rx_poll_dqo`.

## Control Flow

Allocation creates buffer-state storage, optional coherent header buffers, completion and buffer descriptor rings, a page pool for raw addressing or a QPL for registered pages, queue resources, and initial ring state. Starting attaches the ring to a notification block and registers DQO NAPI. Posting computes available buffer-queue slots bounded by completion free slots, allocates backing buffers through `gve_alloc_buffer`, fills optional header buffer addresses, advances the tail, decrements completion free slots, periodically rings the doorbell, and increments `fill_cnt`.

`gve_rx_poll_dqo` loops while budget remains and the completion generation bit shows hardware ownership has flipped. It uses `dma_rmb`, calls `gve_rx_dqo`, advances completion and buffer queue heads, flips generation on wrap, and increments `rx->cnt`. Once an end-of-packet completion leaves an SKB in context, it finalizes metadata and GRO delivery through `gve_rx_complete_skb`.

`gve_rx_dqo` validates `buf_id`, allocation state, and RX error bits. XSK buffers go through `gve_rx_xsk_dqo`. Non-XSK buffers may copy split headers from coherent header storage, reject unreadable netmem when no header split is available, sync DMA, append to an existing SKB, run XDP before SKB creation, copy small packets, or attach page/netmem fragments. Buffer ownership is returned through `gve_free_buffer` or `gve_reuse_buffer`.

## Dependencies

The file includes `gve.h`, `gve_dqo.h`, `gve_adminq.h`, `gve_utils.h`, Linux BPF/IP/IPv6/SKB/slab headers, checksum headers, TCP, and XDP socket headers. It depends on descriptor definitions from `gve_desc_dqo.h`, buffer helpers from `gve_buffer_mgmt_dqo.c`, PTP timestamp state from `gve_ptp.c`, and XDP TX DQO hooks declared in `gve_dqo.h`.

## Integration Points

`gve_main.c` calls DQO RX allocation/lifecycle/posting functions and dispatches DQO NAPI to `gve_rx_poll_dqo`. `gve_ethtool.c` exposes header-split, coalescing, stats, and timestamp capabilities that affect this file. `gve_buffer_mgmt_dqo.c` supplies buffer allocation/recycle primitives. XDP metadata ops in `gve_main.c` expose `gve_xdp_rx_timestamp`.

## Risks

Completion generation-bit handling must be exact; otherwise NAPI can miss or double-consume completions. Invalid buffer IDs or allocation-state mismatches are treated as descriptor errors and drop packets. Header split with unreadable netmem requires careful fallback because packet headers may not be CPU-readable. RSC completion rewrites SKB geometry and must preserve nonempty frags. Timestamp expansion depends on recent NIC clock sync. On-demand copying is triggered when QPL used-buffer pressure is high; allocation failure can drop packets. XDP and XSK paths must return or recycle buffers exactly once.

## Test and Build Signals

Tests should cover DQO RX ring allocation/free, page-pool and QPL modes, header split and unsplit fallback, RSC TCP over IPv4/IPv6, checksum and RSS metadata, hardware RX timestamps and XDP timestamp metadata, XDP actions, AF_XDP RX/TX paths, unreadable netmem cases, invalid completions, buffer posting thresholds, reset after ring stop, and ethtool counters.
