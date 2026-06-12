# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/dma.h

## Purpose
`dma.h` defines b43legacy DMA controller registers, descriptor formats, ring sizing constants, DMA metadata structures, public DMA backend APIs, and disabled-feature stubs.

## Important APIs and Data Structures
- DMA interrupt masks include fatal, nonfatal, and RX-done bits.
- `struct b43legacy_dmadesc32` is the packed hardware descriptor with control and address fields.
- Descriptor control masks define byte count, address extension, table end, IRQ, frame start, and frame end bits.
- Ring constants set descriptor memory size, TX/RX slot counts, RX frame offsets, and RX buffer sizes.
- `struct b43legacy_dmadesc_meta` tracks SKB, DMA address, and last-fragment status.
- `enum b43legacy_dmatype` distinguishes 30-bit and 32-bit DMA engines.
- `struct b43legacy_dmaring` stores descriptor memory, metadata, TX header cache, ring indexes, controller identity, queue state, and debug counters.

## Control Flow
The enabled path exposes inline DMA MMIO read/write helpers that add the ring's controller base to register offsets. It declares init/free, TX suspend/resume, TX, TX status, and RX APIs. The disabled path provides inline stubs so callers compile when DMA support is not selected.

## Dependencies
The header depends on Linux list, spinlock, workqueue, linkage, atomic types, and `b43legacy.h`. It relies on `struct b43legacy_wldev`, `struct sk_buff`, and `struct b43legacy_txstatus` from surrounding driver and networking code.

## Integration Points
`dma.c` implements the enabled APIs. `main.c` uses these APIs during wireless core init/free/start/interrupt processing and TX work. `b43legacy.h` embeds DMA ring pointers in `struct b43legacy_dma` and exposes transfer-mode selection.

## Risks
The descriptor layout and bit masks are hardware ABI. Ring sizes and RX buffer offsets must match firmware expectations. Disabled stubs return success for init/TX operations, so they must only be used in builds where runtime dispatch cannot select DMA. Queue-priority and stopped-state fields must remain consistent with mac80211 queue handling.

## Test/Build Signals
Build DMA-enabled and DMA-disabled configurations. Enabled builds should compile `dma.c` and link all declared APIs; disabled builds should compile callers against stubs. Runtime DMA testing should cover initialization, RX interrupts, TX completion, and queue stop/wake behavior.
