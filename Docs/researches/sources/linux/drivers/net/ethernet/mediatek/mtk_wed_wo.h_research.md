# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_wed_wo.h

## Purpose
This header defines the shared WO MCU protocol, firmware metadata, CCIF queue layout, interrupt bits, firmware names, and public WO/MCU function prototypes used by the MediaTek WED WO implementation.

## Important APIs/Data Structures
Important structures include `struct mtk_wed_mcu_hdr`, `struct mtk_wed_wo_log_info`, `struct mtk_wed_wo_memory_region`, `struct mtk_wed_fw_region`, `struct mtk_wed_fw_trailer`, `struct mtk_wed_wo_queue_regs`, `struct mtk_wed_wo_queue_desc`, `struct mtk_wed_wo_queue_entry`, `struct mtk_wed_wo_queue`, and `struct mtk_wed_wo`. Enums define WO events, memory regions, WO state, done state, and dummy scratch register indices. Prototypes expose MCU send/update/init and WO init/deinit/queue TX APIs.

## Control Flow
The header contributes one inline validator, `mtk_wed_mcu_check_msg()`, which rejects nonzero protocol versions and mismatched header lengths before RX dispatch. The rest of the control flow is declarative: callers use constants for command flags, firmware timeout values, firmware file selection, ring sizes, CCIF channels, and descriptor control bits.

## Dependencies
It includes SKB and netdevice headers and forward-declares `struct mtk_wed_hw`. It assumes bit macros such as `BIT()`/`GENMASK()` are available through included kernel headers in consuming contexts.

## Integration Points
`mtk_wed_mcu.c` consumes firmware region/trailer structures and MCU header/event definitions. `mtk_wed_wo.c` consumes queue structures, CCIF register offsets, descriptor bits, and function prototypes. Firmware names integrate with `MODULE_FIRMWARE()` declarations.

## Risks
Protocol structure packing and endian annotations must match WO firmware exactly. `mtk_wed_mcu_check_msg()` reads `hdr->version` before explicitly checking `skb->len >= sizeof(*hdr)`, so callers must only pass buffers large enough to contain a header. Several state enums are defined here but not exercised in the listed implementation, which can create stale contracts if firmware state handling evolves elsewhere.

## Test/Build Signals
Compile checks should catch descriptor alignment, prototype mismatches, and missing bit macros. Runtime signals include successful validation of MCU responses, correct firmware file resolution, descriptor control interpretation, and command timeouts using `MTK_FW_DL_TIMEOUT`/`MTK_WOCPU_TIMEOUT`.
