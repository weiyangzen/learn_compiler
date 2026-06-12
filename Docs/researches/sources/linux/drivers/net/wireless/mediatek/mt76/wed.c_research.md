# Research: sources/linux/drivers/net/wireless/mediatek/mt76/wed.c

## Purpose
This file integrates mt76 with MediaTek WED hardware offload. It manages WED RX buffer tokens, WED ring setup, offload enable/disable token resizing, WED reset completion, and TC setup delegation.

## Important APIs/Data Structures
Exports include `mt76_wed_release_rx_buf`, `mt76_wed_init_rx_buf`, `mt76_wed_offload_enable`, `mt76_wed_dma_setup`, `mt76_wed_offload_disable`, `mt76_wed_reset_complete`, `mt76_wed_net_setup_tc`, and `mt76_wed_dma_reset`. It uses `struct mtk_wed_device`, `struct mt76_queue`, RX token IDRs, `struct mt76_txwi_cache`, and WED queue flag fields.

## Control Flow
RX buffer init allocates RXWI caches and page-pool buffers, writes WED buffer descriptors, and consumes RX tokens. Failure unwinds through token release and page-pool return. DMA setup inspects queue WED type/ring flags and calls the appropriate WED ring setup API, with special resets for txfree and RRO rings. Offload enable shrinks mt76 token space below WED token start and waits for WED tokens to drain.

## Dependencies
Dependencies include `dma.h`, mt76 token/page-pool helpers, MediaTek WED APIs, optional `CONFIG_NET_MEDIATEK_SOC_WED`, and completion/wait primitives.

## Integration Points
It connects mt76 DMA queues to SoC WED acceleration, HW RRO queues, netdev TC offload, and reset synchronization with the SoC WED driver.

## Risks
Token ownership across mt76 and WED is fragile. Incorrect token size changes, failed unwind, or wrong queue flag restoration can leak RX pages, corrupt WED rings, or block TX waiting for tokens. Reset completion has a fixed timeout.

## Test/Build Signals
Build depends on WED config paths. Runtime signals include successful WED ring setup, traffic offload, RX buffer release without leaks, TC offload acceptance, and no WED reset timeout logs.
