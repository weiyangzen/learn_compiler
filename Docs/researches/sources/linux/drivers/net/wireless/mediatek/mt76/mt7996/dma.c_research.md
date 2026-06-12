# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/dma.c

## Purpose
This file implements MT7996/MT7992/MT7990 DMA queue mapping, WFDMA configuration, queue allocation, NAPI TX cleanup, prefetch setup, WED/NPU/HWRRO integration, DMA start/reset/cleanup, and RRO queue initialization.

## Important APIs/Data Structures
Important APIs include `mt7996_init_tx_queues()`, `mt7996_dma_prefetch()`, `mt7996_dma_start()`, `mt7996_dma_rro_init()`, `mt7996_dma_rro_start()`, `mt7996_dma_init()`, `mt7996_dma_reset()`, and `mt7996_dma_cleanup()`. It fills `dev->q_wfdma_mask`, `dev->q_int_mask`, and `dev->q_id`, and allocates many `mt76_queue` instances for MCU, band data, WA events, tx-free notifications, RRO data, RRO indication/RXDMAD, and MSDU page queues.

## Control Flow
DMA init first builds queue/int mappings by chip and feature, attaches DMA, disables/reset WFDMA, allocates TX/MCU/RX queues with WED or NPU flags where applicable, initializes RX polling and optional NPU RX queues, adds TX NAPI, then enables DMA. DMA enable resets indices, disables delayed interrupts, configures prefetch, HIF idle waits, global config extension bits, RX thresholds, dual-HIF routing, outstanding read tuning, interrupt redirection, and finally starts DMA/interrupts. Reset disables DMA, cleans all TX/RX queues, frees RRO page maps when needed, optionally resets WFSYS and WED, resets queue descriptors, RX resets queues, and reenables DMA.

## Dependencies
It depends on mt76 DMA/queue helpers, MediaTek WED APIs, optional NPU helpers, MT7996 MAC/register definitions, PCIe HIF information, chip identification helpers, and HWRRO mode state.

## Integration Points
PCI/MMIO probe and reset paths call these functions. WED/NPU integration changes queue flags and interrupt masks. RRO start is used after queue allocation to enable hardware reorder offload paths.

## Risks
The queue map is highly chip/feature dependent; incorrect mapping can route interrupts or rings to the wrong band. Dual-HIF and WED/NPU paths alter base addresses, flags, and interrupt ownership. Reset must preserve WED RRO queues selectively to avoid corrupting offloaded state.

## Test/Build Signals
Runtime signals include successful queue allocation for each supported chip/feature combination, TX NAPI cleanup, RX traffic on all valid bands, WED/NPU operation where enabled, HWRRO queue startup, and successful forced/non-forced DMA reset without stuck rings.
