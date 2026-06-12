# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt792x_dma.c

## Purpose
This file implements shared MT792x PCIe WFDMA interrupt, NAPI, DMA enable/disable/reset, queue cleanup, conditional WPDMA reinit, and WFSYS reset logic.

## Important APIs/Data Structures
Important exports include `mt792x_irq_handler()`, `mt792x_irq_tasklet()`, `mt792x_rx_poll_complete()`, `mt792x_dma_enable()`, `mt792x_wpdma_reset()`, `mt792x_wpdma_reinit_cond()`, `mt792x_dma_disable()`, `mt792x_dma_cleanup()`, `mt792x_poll_tx()`, `mt792x_poll_rx()`, and `mt792x_wfsys_reset()`. The key data inputs are `mt792x_irq_map`, WFDMA ring registers, NAPI structs, mt76 queues, and PM state.

## Control Flow
The hard IRQ disables host interrupts and schedules a tasklet when initialized. The tasklet reads/acks interrupt status, handles MCU command wake signals, masks active rings, and schedules TX/RX NAPI. RX poll completion reenables the correct RX interrupt bit. DMA enable configures prefetch windows by chip, resets ring indices, sets global DMA flags, handles MT7925-specific priority bits, marks WFDMA as needing reinit state, and enables ring interrupts. Reset and cleanup stop DMA, reset queues, clear TX status, and reinitialize RX queues. NAPI pollers wake the device through PM before cleaning TX or polling RX.

## Dependencies
It depends on mt76 DMA/queue/NAPI helpers, MT792x register definitions, chip-identification helpers, PM helpers, and tracepoint `trace_dev_irq`.

## Integration Points
MT7925 PCI probe uses these functions for DMA init/reset and IRQ service. Shared PM wake and resume paths call conditional WPDMA reinit.

## Risks
Interrupt masking must align with each transport's `irq_map`; wrong bits can starve queues or livelock interrupts. DMA disable waits for idle and can timeout. Conditional reinit depends on `MT_WFDMA_NEED_REINIT` polarity and must preserve interrupt state.

## Test/Build Signals
Build validates register names and exported symbols. Runtime signals include tasklet/NAPI scheduling under traffic, no DMA busy timeout, successful reset/reinit, and RX/TX continuing after PM wake.
