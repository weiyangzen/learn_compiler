# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/dma.c

## Purpose
This file initializes, starts, polls, and cleans up WPDMA/PDMA rings for mt7615-family MMIO devices. It allocates TX, MCU, firmware-download, and RX queues, installs NAPI handlers, configures DMA scheduler quotas for MT7622/MT7663 variants, enables interrupts, and provides a helper to wait for DMA engines to become idle.

## Important APIs/Data Structures
Public functions are `mt7615_wait_pdma_busy()`, `mt7615_dma_start()`, `mt7615_dma_init()`, and `mt7615_dma_cleanup()`. Internal helpers include `mt7622_init_tx_queues_multi()`, `mt7615_init_tx_queues()`, `mt7615_poll_tx()`, `mt7615_poll_rx()`, `mt7622_dma_sched_init()`, and `mt7663_dma_sched_init()`.

The file configures mt76 queues such as `MT_MCUQ_FWDL`, `MT_MCUQ_WM`, `MT_RXQ_MCU`, `MT_RXQ_MAIN`, `MT_TXQ_PSD`, and per-AC queues. It uses ring sizes including `MT7615_TX_RING_SIZE`, `MT7615_TX_MGMT_RING_SIZE`, `MT7615_TX_MCU_RING_SIZE`, `MT7615_TX_FWDL_RING_SIZE`, `MT7615_RX_MCU_RING_SIZE`, and `MT7615_RX_RING_SIZE`.

## Control Flow
`mt7615_dma_init()` attaches mt76 DMA support, writes global WPDMA configuration, applies MT7615-specific prefetch/abort settings, resets ring indexes, initializes TX queues, allocates MCU and main RX rings, disables delayed interrupts, initializes RX NAPI queues, adds/enables TX NAPI, waits briefly for DMA idle, enables RX/MCU interrupts, and calls `mt7615_dma_start()`.

`mt7615_dma_start()` enables TX/RX DMA and TX writeback. It additionally programs MT7622 or MT7663 scheduler registers and enables MT7663 MCU error interrupts. TX/RX NAPI handlers take a PM reference; if the device is asleep, they complete NAPI and schedule wake work instead of touching queues. Cleanup disables DMA, asserts software reset, and delegates buffer teardown to mt76.

## Dependencies
The file depends on `mt7615.h`, shared `../dma.h`, `mac.h`, mt76 DMA helpers, Connac PM helpers, NAPI, and hardware register definitions. Chip predicates such as `is_mt7615`, `is_mt7622`, and `is_mt7663` select variant-specific paths.

## Integration Points
The PCI/MMIO probe path calls DMA initialization before normal operation. RX queues feed frames to the MAC RX path through mt76 queue infrastructure, while TX cleanup feeds tx-status and token freeing. Interrupt masks set here must match the IRQ handler and queue allocation layout. PM wake work in `mac.c` and TX worker paths rely on these NAPI/queue conventions.

## Risks
DMA configuration is variant-sensitive. Incorrect queue IDs, ring sizes, or scheduler quotas can hang TX/RX or starve firmware queues. PM reference handling in NAPI must be balanced to avoid sleeping device access or permanent awake state. `mt7615_wait_pdma_busy()` has separate MT7663 checks for TX index, PSE source count, and busy index; missing one can hide teardown/reset hazards.

## Test/Build Signals
Build signals include successful compilation for MT7615E/MT7622/MT7663 MMIO variants. Runtime signals include successful queue allocation, interrupts arriving for RX and MCU events, NAPI polling without PM warnings, TX completion cleanup, no `PDMA engine busy` or `PSE engine busy` errors during reset/stop, and working firmware download over the FWDL queue.
