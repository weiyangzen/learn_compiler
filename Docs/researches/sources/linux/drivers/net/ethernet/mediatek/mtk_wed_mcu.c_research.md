# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_wed_mcu.c

## Purpose
This file implements the MCU side of MediaTek WED WO support: command SKB construction, response waiting, unsolicited event handling, reserved-memory firmware loading, and WO firmware boot polling. It is the bridge between `struct mtk_wed_device` control requests and the WO command queues managed by `mtk_wed_wo.c`.

## Important APIs/Data Structures
Key exported/internal APIs are `mtk_wed_mcu_send_msg()`, `mtk_wed_mcu_msg_update()`, `mtk_wed_mcu_rx_event()`, `mtk_wed_mcu_rx_unsolicited_event()`, and `mtk_wed_mcu_init()`. The file uses `struct mtk_wed_mcu_hdr`, `struct mtk_wed_wo_memory_region`, `struct mtk_wed_fw_region`, and `struct mtk_wed_fw_trailer` from `mtk_wed_wo.h`. A static `mem_region[]` maps named reserved-memory regions for `wo-emi`, `wo-ilm`, `wo-data`, and `wo-boot`.

## Control Flow
`mtk_wed_mcu_send_msg()` allocates an SKB, serializes access with `wo->mcu.mutex`, prepends a command header, submits it through `mtk_wed_wo_queue_tx_skb()`, and optionally waits on `wo->mcu.wait` for matching sequence responses. RX responses are queued by `mtk_wed_mcu_rx_event()`, while unsolicited events are parsed by command type for log dump, profiling, or RX counter updates. Firmware initialization maps reserved regions, selects firmware by WED version/index and compatible string, copies trailer-described regions into matching physical regions, writes boot registers, releases CPU reset, and waits for the FW download dummy register to clear.

## Dependencies
The file depends on Linux firmware loading, OF reserved memory, syscon/MMIO helpers, SKB queues, endian helpers, `mtk_wed_regs.h`, `mtk_wed_wo.h`, and `mtk_wed.h`. It calls WED register helpers such as `wed_w32()`/`wed_r32()` and uses `mtk_wed_get_rx_capa()` before sending update messages.

## Integration Points
`mtk_wed_wo.c` delivers received command frames into this file and consumes `mtk_wed_mcu_init()` during WO initialization. WLAN integration happens through `wed->wlan.update_wo_rx_stats`. Firmware artifacts are declared with `MODULE_FIRMWARE()` for mt7981, mt7986, and mt7988 WO binaries.

## Risks
Firmware trailer parsing trusts `fw->size` to contain a valid trailer and region table; malformed images could underflow pointer math before region validation. `mem_region[]` is static and carries `consumed` state across calls, so repeated init paths need careful ordering. Response matching discards nonmatching SKBs after `-EAGAIN`, making out-of-order responses sensitive to command serialization assumptions.

## Test/Build Signals
Build requires firmware constants from `mtk_wed_wo.h`, register names from `mtk_wed_regs.h`, and definitions for WED helper APIs. Runtime validation should cover firmware load success, timeout from `MTK_FW_DL_TIMEOUT`, response sequence matching, unsolicited log/profiling events, and RX stats update delivery.
