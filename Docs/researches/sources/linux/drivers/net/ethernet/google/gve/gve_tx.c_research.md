# Research: sources/linux/drivers/net/ethernet/google/gve/gve_tx.c

## Purpose

This file implements the legacy GQI transmit datapath. It allocates and frees TX rings, manages the registered-segment FIFO used when raw DMA addressing is unavailable, maps or copies SKB data into transmit descriptors, handles TSO/checksum/path metadata, supports XDP and AF_XDP transmit, cleans completions, wakes stopped queues, and provides TX work-pending checks for NAPI.

## Important APIs and Data Structures

- Ring lifecycle: `gve_tx_alloc_rings_gqi`, `gve_tx_free_rings_gqi`, `gve_tx_start_ring_gqi`, `gve_tx_stop_ring_gqi`.
- TX FIFO: `gve_tx_fifo_init`, `gve_tx_alloc_fifo`, `gve_tx_free_fifo`, `gve_tx_clear_buffer_state`.
- TX descriptors: `gve_tx_fill_pkt_desc`, `gve_tx_fill_mtd_desc`, `gve_tx_fill_seg_desc`.
- Send path: `gve_tx`, `gve_maybe_stop_tx`, `gve_tx_add_skb_copy`, `gve_tx_add_skb_no_copy`.
- Completion path: `gve_clean_tx_done`, `gve_clean_xdp_done`, `gve_tx_poll`, `gve_xdp_poll`, `gve_tx_clean_pending`.
- XDP/XSK TX: `gve_xdp_xmit_gqi`, `gve_xdp_xmit_one`, `gve_xdp_tx_flush`, `gve_xsk_tx_poll`.
- Event counter: `gve_tx_load_event_counter`.

## Control Flow

Ring allocation creates per-descriptor state, coherent descriptor memory, optional QPL and vmapped FIFO for registered-segment mode, and queue resources. Start attaches the ring to a notification block and NAPI; stop removes NAPI, cleans outstanding descriptors, resets BQL state, and detaches the block.

The netdevice TX path enters `gve_tx`. It selects the queue from `skb_get_queue_mapping`, calls `gve_maybe_stop_tx` to ensure descriptor and FIFO capacity, then either maps SKB data directly in raw-addressing mode or copies it into the QPL FIFO in registered-segment mode. The descriptor writer emits a packet descriptor, optional metadata descriptor when `skb->l4_hash` is set, optional extra linear segment for GSO, and fragment segment descriptors. Successful sends update BQL, call `skb_tx_timestamp`, advance `tx->req`, and ring the doorbell unless xmit_more batching defers it.

Completion polling reads the device event counter, computes completed descriptors, unmaps DMA in raw mode, consumes SKBs, frees FIFO space in copy mode, updates stats and BQL, and wakes a stopped queue when resources recover. XDP TX reuses the FIFO copy machinery, records XDP frame or XSK completion state, and rings the same GQI doorbell.

## Dependencies

The file includes `gve.h`, `gve_adminq.h`, `gve_utils.h`, Linux IP/TCP/vmalloc/SKB headers, and AF_XDP headers. It depends on descriptor formats from `gve_desc.h`, page-list allocation/registration from `gve_main.c`, queue resource doorbell indices, netdev BQL, DMA mapping APIs, XDP frame return APIs, and XSK TX queue APIs.

## Integration Points

`gve_main.c` dispatches `ndo_start_xmit` to `gve_tx` in GQI mode, calls GQI TX allocation/start/stop/free functions, and invokes `gve_tx_poll`, `gve_xdp_poll`, and `gve_tx_clean_pending` from GQI NAPI. `gve_rx.c` uses `gve_xdp_xmit_one` and `gve_xdp_tx_flush` for XDP_TX. Ethtool stats read counters maintained here.

## Risks

Registered-segment FIFO allocations must be freed in order; descriptor completion accounting must preserve that invariant. `gve_maybe_stop_tx` must avoid races between xmit-side cleaning and NAPI cleaning through `clean_lock`. Raw DMA mapping failure must unmap all previously mapped fragments and drop exactly once. Descriptor count calculations must stay within `MAX_TX_DESC_NEEDED`, especially with GSO, metadata, and fragmented SKBs. XDP/XSK TX shares queue resources and needs locking around `xdp_lock`. Doorbell batching with `netdev_xmit_more` means failures may still need a ring to flush earlier descriptors.

## Test and Build Signals

Tests should cover GQI TX in raw and QPL modes, fragmented SKBs, TSO IPv4/IPv6, checksum offload, path metadata for `l4_hash`, DMA mapping failure unwind, queue stop/wake behavior, BQL accounting, TX timeout recovery, XDP transmit and redirect, AF_XDP TX completions, descriptor ring wrap, and ethtool TX counters.
