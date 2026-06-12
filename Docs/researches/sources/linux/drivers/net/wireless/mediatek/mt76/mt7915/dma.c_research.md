# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/dma.c

## Purpose
This file configures, starts, resets, and cleans up DMA rings for MT7915-family devices. It maps logical TX/RX/MCU queues to hardware WFDMA rings, handles WED acceleration, initializes ring prefetch, controls interrupts, and performs DMA reset recovery.

## Important APIs/data structures
- `mt7915_init_tx_queues()` initializes per-PHY TX queues and adjusts ring bases for active WED devices.
- `mt7915_dma_config()` fills `dev->q_int_mask`, `dev->q_id`, and `dev->wfdma_mask` for MT7915 versus later chips and WED/non-WED cases.
- `mt7915_dma_prefetch()` programs ring prefetch windows for primary and optional secondary HIF.
- `mt7915_dma_start()` enables WFDMA engines and IRQs, and starts WED if needed.
- `mt7915_dma_init()` allocates TX, MCU, RX, WA, and optional band1 queues, attaches DMA, enables NAPI, and starts DMA.
- `mt7915_dma_reset()` cleans queues, optionally resets WFSYS/WED, resets ring indices, and restarts DMA.
- `mt7915_dma_cleanup()` disables DMA and delegates mt76 DMA cleanup.

## Control flow
Initialization first computes queue mappings, attaches DMA, disables/reset WFDMA, configures WED host settings, allocates per-band TX queues, MCU queues, WM/WA event queues, data RX queues for active bands, WA tx-free queues, initializes mt76 RX queues/NAPI, and enables DMA. Start enables WFDMA global TX/RX bits unless in reset mode, derives an IRQ mask from MCU and active band queues, optionally starts WED with a widened mask, then enables interrupts. Reset cleans all TX/RX/MCU queues, resets WFSYS if forced, resets WED and DMA rings, reinitializes tokens/status, resets RX buffers, restores RX writeback settings where needed, and restarts DMA.

## Dependencies
It includes `mt7915.h`, `../dma.h`, and `mac.h`. It depends on mt76 DMA/queue APIs, WED APIs (`mtk_wed_device_*`), chip helpers (`is_mt7915`, `is_mt7916`, `is_mt798x`), HIF2 state, MCU WED RX stats enabling, and register definitions for WFDMA, interrupts, and ring bases.

## Integration points
`init.c` calls `mt7915_dma_init()` during hardware initialization and `mt7915_dma_cleanup()` during stop. `mac.c` reset work calls `mt7915_dma_reset()`. TX/RX dispatch in `mac.c` relies on queue IDs and interrupt masks configured here.

## Risks
Queue mapping differs substantially across MT7915, MT7916, MT798x, WED, and HIF2; a wrong mapping can route interrupts or buffers to the wrong queue. Reset must clean tokens, DMA rings, WED state, and NAPI in the right order to avoid leaks or use-after-free. WED RX token size adjustments must match allocated RX rings.

## Test/build signals
Build should cover WED and non-WED, MT798x and PCIe paths. Runtime signals include RX/TX on both bands, MCU event delivery, tx-free processing, successful firmware reset recovery, no stuck WFDMA busy bits, correct interrupt masks, and no DMA mapping leaks during unload/reset.
