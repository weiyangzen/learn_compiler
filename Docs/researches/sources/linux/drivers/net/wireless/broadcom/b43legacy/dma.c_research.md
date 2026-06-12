# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/dma.c

## Purpose
`dma.c` implements the b43legacy DMA backend: descriptor ring allocation, controller reset/setup/cleanup, TX descriptor construction, RX buffer recycling, TX status completion, queue stopping/waking, and suspend/resume of TX DMA channels.

## Important APIs and Data Structures
- `struct b43legacy_dmaring` and `struct b43legacy_dmadesc_meta` are defined in `dma.h` and manipulated throughout this file.
- `op32_*` helpers implement 32-bit DMA descriptor lookup, descriptor fill, TX poke, suspend/resume, and RX index access.
- `b43legacy_dma_init()` and `b43legacy_dma_free()` allocate/free all TX and RX rings.
- `b43legacy_dma_tx()` maps an SKB into a TX header descriptor plus payload descriptor.
- `b43legacy_dma_handle_txstatus()` parses cookies, unmaps descriptors, returns TX status to mac80211, and wakes queues.
- `b43legacy_dma_rx()` processes completed RX descriptors and forwards data or TX status records.

## Control Flow
Initialization detects 30-bit versus 32-bit DMA address support, sets the coherent DMA mask, records the SSB translation bits, creates six TX rings, creates RX ring 0, and creates RX ring 3 on older cores. Ring setup allocates metadata, optional TX header cache, coherent descriptor memory, fills RX buffers for RX rings, writes ring bus addresses, and enables the DMA controller.

TX maps mac80211 queue priority to a TX ring, checks for stopped/full rings, reserves one slot for the firmware TX header and one for payload, generates the b43legacy TX header with a cookie that encodes ring and slot, maps both buffers, uses a GFP_DMA bounce SKB if required by DMA address limits, writes descriptors, and pokes the hardware index. If free slots drop below the per-packet need, the corresponding mac80211 queue is stopped.

TX status parses the cookie back to ring/slot, validates in-order completion, unmaps the header and payload descriptors, rebuilds mac80211 retry status, completes the SKB through `ieee80211_tx_status_irqsafe()`, decrements used slots, updates last-TX time, clears stopped state, wakes the queue, and schedules TX work.

RX reads the hardware current slot and walks pending descriptors. Ring 3 on old cores carries hardware TX status and is recycled after `b43legacy_handle_hwtxstatus()`. Ring 0 carries RX frames: it validates length, allocates a replacement descriptor buffer before unmapping the old one, adjusts the SKB by frame offset, and calls `b43legacy_rx()`.

## Dependencies
This file depends on Linux DMA mapping APIs, SKB helpers, delays, mac80211 status callbacks, and local headers `b43legacy.h`, `dma.h`, `main.h`, `debugfs.h`, and `xmit.h`. It calls SSB DMA translation helpers and b43legacy TX/RX/status functions from xmit and main paths.

## Integration Points
`main.c` selects this backend through `b43legacy_using_pio()`, calls init/free during core lifecycle, calls RX from the interrupt tasklet, and routes TX work through `b43legacy_dma_tx()`. `xmit.c` supplies TX headers and consumes RX frames/TX status. Debugfs dynamic flags control verbose logging and overflow injection.

## Risks
Descriptor accounting is fragile: each TX packet consumes exactly two slots and completion assumes in-order firmware status. DMA address limitations require fallback bounce allocation, and failure handling must roll back ring state correctly. RX replacement is allocated before old buffer handoff to avoid descriptor starvation. The current priority mapping forcibly returns `tx_ring1`, so queue priority fields may not reflect actual ring usage. Fatal DMA interrupt handling in `main.c` restarts the controller.

## Test/Build Signals
Build requires `CONFIG_B43LEGACY_DMA=y`. Runtime signals include successful DMA mask negotiation or PIO fallback, `DMA-*-bit initialized` debug output, no DMA queue overflow under traffic, queue stop/wake behavior under load, RX delivery without buffer-too-small errors, and clean suspend/resume of all TX rings.
