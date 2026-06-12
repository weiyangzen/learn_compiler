# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/dma.c

## Purpose

`dma.c` implements the brcmsmac DMA engine wrapper for Broadcom D11 wireless cores. It owns descriptor-ring allocation, initialization, reset, RX buffer posting and harvest, TX descriptor enqueue/reclaim, AMPDU batching handoff, and small exported counters for upper driver flow control. The implementation is centered on 64-bit DMA descriptors and BCMA register access, while preserving address-extension and descriptor-alignment handling for PCI/PCIe-style host mappings.

## Important APIs and Data Structures

- `struct dma64desc` is the hardware descriptor layout: `ctrl1`, `ctrl2`, `addrlow`, and `addrhigh`, stored little-endian for DMA consumption.
- `struct dma_info` is the private engine state behind public `struct dma_pub`; it stores BCMA core/device pointers, TX/RX register bases, coherent descriptor rings, software skb pointer arrays, ring indices (`txin`, `txout`, `rxin`, `rxout`), DMA offset/address-extension fields, RX buffer sizing, and the `brcms_ampdu_session`.
- `dma_attach()` allocates and configures `struct dma_info`, detects DMA64/address-extension/alignment behavior, allocates TX/RX pointer arrays and coherent descriptor rings, and initializes the AMPDU session.
- `dma_detach()` releases coherent rings, skb pointer arrays, and private state.
- RX API: `dma_rxinit()`, `dma_rxfill()`, `dma_rx()`, `dma_rxreclaim()`, `dma_rxreset()`.
- TX API: `dma_txinit()`, `dma_txfast()`, `dma_kick_tx()`, `dma_txreclaim()`, `dma_getnexttxp()`, `dma_txpending()`, `dma_txreset()`, `dma_txsuspend()`, `dma_txsuspended()`, `dma_txresume()`.
- Utility exports include `dma_counterreset()`, `dma_getvar()`, and `dma_walk_packets()`.

## Control Flow

Attach begins by allocating `dma_info`, recording D11 DMA register bases, selecting defaults for parity and RX overflow behavior, copying tunables, deriving PCI/PCIe DMA address offsets, checking address-extension support, probing descriptor alignment requirements, and allocating descriptor rings with `dma_ringalloc()`. If any allocation or address constraint fails, the error path calls `dma_detach()`.

TX initialization clears the descriptor ring, initializes base-address registers either before or after enabling the channel depending on alignment requirements, enables transmit DMA, and sets `txavail` to `ntxd - 1`. `dma_txfast()` rejects zero-length packets, checks descriptor availability, decides whether the skb is AMPDU from `IEEE80211_SKB_CB()`, either queues it into an AMPDU session or maps/enqueues it directly with `dma_txenq()`, updates `txavail`, and writes the TX pointer register when data should be kicked to hardware. AMPDU frames are finalized when the session is full, the ring is full, or the DMA engine is idle.

TX reclaim computes the reclaim boundary from hardware current/active descriptor registers unless reclaiming all descriptors. It walks descriptors from `txin` to the boundary, unmaps DMA mappings, clears descriptor addresses to sentinel values, returns the associated skb, advances `txin`, and recalculates `txavail`. `dma_txreclaim()` frees returned skbs unless the engine is in unframed mode.

RX initialization clears the descriptor ring, sets the descriptor-table base, and enables receive DMA with RX offset, parity-disable, and overflow behavior encoded in the control register. `dma_rxfill()` computes how many buffers are needed to maintain `nrxpost`, allocates skbs with optional extra headroom, maps them for DMA, writes RX descriptors, advances `rxout`, and updates the hardware RX pointer. `dma_rx()` harvests completed descriptors using the hardware current descriptor pointer, reads the frame length from the DMA header, trims buffers, handles multi-descriptor frames, discards giant frames when scatter is disabled, and splices complete frame buffers into the caller's skb list.

Reset paths disable TX or RX DMA and spin on hardware status until the channel reports disabled, with TX first issuing a suspend request and adding a short post-disable delay.

## Dependencies

This file depends on Linux DMA and networking primitives (`dma_alloc_coherent`, `dma_map_single`, `dma_unmap_single`, `struct sk_buff`, `struct sk_buff_head`), BCMA register helpers (`bcma_read32`, `bcma_write32`, `bcma_set32`, `bcma_mask32`, `bcma_maskset32`), brcm utility allocation helpers (`brcmu_pkt_buf_get_skb`, `brcmu_pkt_buf_free_skb`), and brcmsmac internals from `main.h`, `soc.h`, `scb.h`, `ampdu.h`, `debug.h`, and trace events. `dma.h` supplies the public API, range enum, and the BCM47XX DMA length workaround.

## Integration Points

The rest of brcmsmac treats the returned `struct dma_pub *` as an opaque handle while reading counters and `txavail`. The common MAC layer supplies `struct brcms_c_info`, firmware-derived tunables, and AMPDU state helpers. TX paths integrate with mac80211 through `struct ieee80211_tx_info` stored in skb control blocks, and `dma_walk_packets()` lets higher-level code update queued packet metadata. RX paths provide completed skb chains back to the common receive path after `dma_rxfill()` has kept the ring stocked.

## Risks

- Ring arithmetic assumes descriptor counts are powers of two; `xxd()` masks with `n - 1` rather than using modulo.
- DMA address-extension handling only covers the coded PCI high-bit patterns; wrong offsets or unsupported high physical addresses cause attach failure or bad DMA.
- Allocation uses `GFP_ATOMIC`, which avoids sleeping but increases failure risk under pressure, especially for coherent descriptor rings and RX buffer refill.
- `dma_rxfill()` returns `false` on mapping failure without explicitly preserving all partially posted state beyond prior descriptor updates, so callers must retry/refill carefully.
- Multi-buffer RX is discarded unless `DMA_CTRL_RXMULTI` is enabled; large frames can increment `rxgiants` and be dropped.
- TX mapping failure in `dma_txenq()` frees the skb but does not return an enqueue error to `dma_txfast()`, so accounting depends on subsequent `txavail` state rather than a direct failure signal.
- Hardware polling uses bounded `SPINWAIT()` loops; reset success depends on D11 DMA status reaching expected states within those limits.

## Test and Build Signals

Compile coverage requires kernel configuration paths that include brcmsmac, BCMA, mac80211, cfg80211, and DMA mapping APIs. Useful build signals include type compatibility for BCMA register offsets, `struct ieee80211_tx_info` access, and `struct brcms_ampdu_session` helper calls. Runtime validation should exercise attach/detach, RX refill and receive, TX enqueue/reclaim, AMPDU finalization, TX/RX reset, descriptor exhaustion, mapping failure handling, and BCM47XX-specific length-spin behavior when that platform option is enabled.
