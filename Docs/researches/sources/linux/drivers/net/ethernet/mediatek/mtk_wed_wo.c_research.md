# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_wed_wo.c

## Purpose
This file implements the WED WO CCIF transport: MMIO register access, IRQ masking, tasklet-driven RX handling, TX/RX descriptor ring allocation, SKB transmission to the WO MCU, and WO hardware initialization/deinitialization.

## Important APIs/Data Structures
Externally visible APIs are `mtk_wed_wo_queue_tx_skb()`, `mtk_wed_wo_init()`, and `mtk_wed_wo_deinit()`. Core structures come from `mtk_wed_wo.h`: `struct mtk_wed_wo`, `struct mtk_wed_wo_queue`, `struct mtk_wed_wo_queue_desc`, `struct mtk_wed_wo_queue_entry`, and `struct mtk_wed_wo_queue_regs`.

## Control Flow
`mtk_wed_wo_init()` allocates the WO object, stores it on `hw->wed_wo`, initializes CCIF hardware/rings/IRQ, then calls `mtk_wed_mcu_init()` to load firmware. RX IRQs disable the interrupt mask and schedule a tasklet. The tasklet reads channel status, processes RX descriptors with `mtk_wed_wo_rx_run_queue()`, builds SKBs from page fragments, validates MCU headers, and dispatches either response events or unsolicited events. TX uses preallocated page fragments: `mtk_wed_wo_queue_tx_skb()` copies SKB bytes into the next descriptor, marks DMA done, kicks the ring, and notifies CCIF.

## Dependencies
The file depends on DMA mapping/page fragments, IRQ/tasklet APIs, OF phandles, syscon regmap lookup, bitfield helpers, `mtk_wed.h`, `mtk_wed_regs.h`, and `mtk_wed_wo.h`. It calls MCU functions implemented by `mtk_wed_mcu.c`.

## Integration Points
Device tree supplies the `mediatek,wo-ccif` phandle and IRQ. `mtk_wed_mcu.c` uses this file as the message transport. Register layout for queue base/count/index fields is encoded with `MTK_WED_WO_CCIF_DUMMY*` and `MTK_WED_WO_CCIF_SHADOW*` constants.

## Risks
`of_node_put(np)` is only reached on error after parsing the CCIF phandle, so normal success retains the node reference. Queue refill failures are partial and can leave fewer buffers than descriptors. TX assumes `entry->len` has been populated by the initial non-RX refill. Deinit assumes `hw->wed_wo` is valid and initialized.

## Test/Build Signals
Build requires regmap, tasklet, DMA, and MCU prototypes to match. Runtime signals include successful IRQ request, TX/RX descriptor DMA allocation, RX interrupt acknowledgement, valid MCU header length checks, firmware init completion, and clean deinit without DMA mapping leaks.
