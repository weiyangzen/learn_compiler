# Research: sources/linux/drivers/net/ethernet/google/gve/gve_rx.c

## Purpose

This file implements the legacy GQI receive datapath. It allocates and frees GQI RX rings, manages raw-DMA and QPL receive buffers, builds SKBs from single- and multi-fragment receive descriptors, runs XDP and AF_XDP redirect support, refills hardware-visible buffers, rings RX doorbells, and reports RX work to NAPI.

## Important APIs and Data Structures

- Ring lifecycle: `gve_rx_alloc_ring_gqi`, `gve_rx_alloc_rings_gqi`, `gve_rx_free_ring_gqi`, `gve_rx_free_rings_gqi`, `gve_rx_start_ring_gqi`, `gve_rx_stop_ring_gqi`.
- RX state: `gve_rx_ctx` tracks multi-fragment SKB assembly, total size, fragment count, and drop state.
- Buffer state: `gve_rx_slot_page_info`, `rx->data.data_ring`, optional `rx->data.qpl`, and QPL copy pool.
- Packet handling helpers: `gve_rx_add_frags`, `gve_rx_skb`, `gve_rx_qpl`, `gve_rx_raw_addressing`, `gve_rx_copy_to_pool`.
- XDP helpers: `gve_xdp_redirect`, `gve_xdp_done`, `gve_xsk_pool_redirect`.
- Polling helpers: `gve_rx_work_pending`, `gve_rx_refill_buffers`, `gve_rx_poll`.

## Control Flow

Allocation creates the data ring, optional QPL, QPL copy pool, prefilled pages, queue resources, and receive descriptor ring. In QPL mode, descriptors point to registered page offsets and nonrecyclable packet data may be copied into a separate copy pool. In raw-addressing mode, each slot owns a DMA-mapped page and refill can replace pages the stack still owns.

NAPI enters `gve_rx_poll`, which calls `gve_clean_rx_done`. The clean loop checks descriptor sequence numbers, allows budget overrun only to finish an in-flight packet, prefetches ahead, and calls `gve_rx` for each descriptor. `gve_rx` validates error and length fields, syncs DMA, applies the two-byte first-fragment pad, optionally runs XDP on single-fragment packets, builds SKBs by copy or page frags, sets checksum/RSS metadata on the first fragment, and sends completed packets through GRO. Multi-fragment context is cleared only at end-of-packet.

After descriptor consumption, the cleaner updates stats, flushes XDP TX/redirects if needed, refills raw-addressing buffers when below threshold, increments QPL fill count directly in QPL mode, and rings the RX doorbell.

## Dependencies

The file includes `gve.h`, `gve_adminq.h`, `gve_utils.h`, Linux Ethernet/filter headers, and XDP/AF_XDP headers. It depends on descriptor definitions from `gve_desc.h`, page allocation helpers from `gve_main.c`, XDP TX helpers from `gve_tx.c`, queue mapping helpers from common driver headers, and Linux NAPI/GRO/DMA APIs.

## Integration Points

`gve_main.c` calls the GQI RX lifecycle functions during queue allocation/start/stop/free, NAPI dispatches to `gve_rx_poll`, and GQI interrupt rearm checks `gve_rx_work_pending`. `gve_tx.c` provides `gve_xdp_xmit_one` and `gve_xdp_tx_flush` used by XDP_TX. Ethtool stats read counters maintained here.

## Risks

RX sequence handling is strict; an incomplete packet when the next sequence is unexpected triggers reset. Page-count bias and flip/copy decisions must avoid reusing pages held by SKBs. QPL mode cannot give hardware arbitrary replacement pages, so copy-pool pressure and allocation failure can drop packets. XDP is only run for single-fragment packets here; multi-fragment behavior remains SKB based. DMA sync ranges must match raw vs QPL addressing. The function can intentionally exceed NAPI budget to complete an in-flight packet, so callers must account for that behavior.

## Test and Build Signals

Runtime tests should cover GQI RX in raw and QPL modes, small-packet copybreak, multi-fragment packets, checksum/RSS metadata, XDP_PASS/DROP/TX/REDIRECT, AF_XDP redirect, copy-pool allocation pressure, raw buffer refill failures, descriptor error handling, sequence mismatch reset, and ethtool RX stats.
