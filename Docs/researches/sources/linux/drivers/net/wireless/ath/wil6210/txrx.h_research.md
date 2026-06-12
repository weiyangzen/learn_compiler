# Research: sources/linux/drivers/net/wireless/ath/wil6210/txrx.h

## Purpose

`txrx.h` is the shared legacy TX/RX descriptor contract for the wil6210 data path. It defines legacy DMA descriptor layouts, descriptor bit positions, EAPOL key parsing structures, SKB control-buffer overlays, ring utility helpers, and public TX/RX helper prototypes consumed by `txrx.c`, `txrx_edma.c`, and the wider driver interface declared in `wil6210.h`.

## Important APIs and Data Structures

- Address helpers: `wil_desc_addr()` and `wil_desc_addr_set()` convert between `dma_addr_t` and `struct wil_ring_dma_addr`.
- Legacy descriptors: `struct vring_tx_mac`, `struct vring_tx_dma`, `struct vring_tx_desc`, `struct vring_rx_mac`, `struct vring_rx_dma`, and `struct vring_rx_desc` describe the 32-byte hardware descriptor format.
- Descriptor unions: `union wil_tx_desc`, `union wil_rx_desc`, and `union wil_ring_desc` let one `struct wil_ring` store either legacy or enhanced descriptors.
- RX metadata overlay: `struct skb_rx_info` stores a legacy RX descriptor plus software CID in `skb->cb`; `wil_skb_rxdesc()`, `wil_skb_get_cid()`, and `wil_skb_set_cid()` access it.
- Bit helpers: `wil_rxdesc_tid()`, `wil_rxdesc_cid()`, `wil_rxdesc_mid()`, `wil_rxdesc_ftype()`, `wil_rxdesc_seq()`, `wil_rxdesc_security()`, `wil_rxdesc_mcs()`, and related functions decode RX descriptor fields.
- Ring helpers: `wil_ring_is_empty()`, `wil_ring_next_tail()`, `wil_ring_advance_head()`, `wil_ring_is_full()`, `wil_ring_used_tx()`, `wil_ring_avail_tx()`, and `wil_get_min_tx_ring_id()` centralize software-ring arithmetic.
- Network helpers: `wil_skb_get_da()`, `wil_skb_get_sa()`, `wil_need_txstat()`, and `wil_consume_skb()` handle Ethernet addressing and wifi-status completion.

## Control Flow

This header has no standalone runtime loop, but its inline helpers sit on critical paths. TX code maps buffers, populates `union wil_tx_desc`, advances ring heads with the ring helpers, and later completes SKBs through `wil_consume_skb()`. RX code copies descriptors or status into `skb->cb`, decodes CID/TID/MID/security/MCS via inline bit extractors, and passes the metadata into reorder, crypto, and netif delivery.

The header also abstracts the first usable TX ring ID: legacy DMA starts at ring 0, while enhanced DMA reserves ring 0 for RX and starts TX at ring 1. That helper directly affects ring scans in `txrx.c`.

## Dependencies

The header includes `<net/sock.h>`, `wil6210.h`, and `txrx_edma.h`. This creates a two-way type contract: `wil6210.h` declares common state and `struct wil_txrx_ops`, while `txrx_edma.h` contributes enhanced descriptor types embedded in descriptor unions. The bit extraction helper `WIL_GET_BITS()` and `struct wil_ring` come from `wil6210.h`.

## Integration Points

- `txrx.c` uses nearly every legacy descriptor type and ring helper in this header.
- `txrx_edma.c` uses the common unions, ring arithmetic, `wil_get_min_tx_ring_id()`, SKB address helpers, `wil_consume_skb()`, and shared prototypes.
- RX reorder code consumes `wil_rx_reorder()`, `wil_rx_bar()`, and `wil_tid_ampdu_rx_*()` declarations from this header.
- Public helper prototypes expose common delivery and latency functions: `wil_netif_rx_any()`, `wil_netif_rx()`, `wil_tx_data_init()`, `wil_init_txrx_ops_legacy_dma()`, and `wil_tx_latency_calc()`.

## Risks

- Hardware bitfield definitions must match firmware/HW exactly; small shifts or masks change CID/TID/security/checksum interpretation.
- `skb->cb` has a strict size limit; `BUILD_BUG_ON()` checks in C files assume `struct skb_rx_info` and EDMA status overlays fit.
- Header inclusion is tightly coupled with `txrx_edma.h`; changes can create circular or incomplete-type problems.
- The viewed source contains an extra closing brace immediately after `wil_rxdesc_security()`, which is a direct compile risk if present in the build input.
- `wil_rxdesc_retry()` extracts bit 31 from `mac.d0`, overlapping the documented extended subtype field; that may be intentional for available metadata but should be treated carefully.

## Test and Build Signals

- Build signals should include C compilation of both legacy and EDMA data paths because this header binds both descriptor families.
- Static checks should verify `sizeof(union wil_ring_desc) == 32` assumptions used by both allocation paths.
- Packet tests should validate descriptor decoding for data, BAR/non-data, multicast, protected frames, SNAP-aligned RX, and CID values above the legacy 3-bit descriptor range.
- The stray brace near the RX descriptor helpers should be caught by a normal compiler parse before runtime tests.
