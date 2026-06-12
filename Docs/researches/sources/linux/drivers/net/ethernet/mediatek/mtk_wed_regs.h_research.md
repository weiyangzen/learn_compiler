# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_wed_regs.h

## Purpose
This header is the register and descriptor contract for MediaTek WED, WDMA, WPDMA, RRO, route queue, RX buffer manager, AMSDU, and PCIe-related register programming. It provides offsets, bit masks, and the base WDMA descriptor layout used by WED implementation files.

## Important APIs/Data Structures
The only C structure is `struct mtk_wdma_desc`, a packed/aligned four-word DMA descriptor with `buf0`, `ctrl`, `buf1`, and `info`. Most of the file is `#define` constants using `BIT()` and `GENMASK()` for reset bits, global config bits, interrupt masks, ring offsets, descriptor control fields, MIB counters, queue manager fields, RRO address/PN check fields, AMSDU monitor fields, and PCIe base addresses.

## Control Flow
There is no runtime control flow. The header shapes control flow in users by grouping hardware state into named register blocks: reset/control first, interrupt and DMA rings next, WDMA/WPDMA configuration, then v2/v3 RX/RRO/AMSDU extensions. Macros with `_n` parameters compute per-ring or per-counter offsets.

## Dependencies
The header assumes Linux bitfield macros are included before use by consuming C files. In this subset, `mtk_wed_mcu.c` uses `MTK_WED_SCR0`, while `mtk_wed_wo.c` uses queue/CCIF definitions from `mtk_wed_wo.h` plus WED register helpers from this hardware map.

## Integration Points
This is a shared low-level map for MediaTek Ethernet/WED code. It integrates with firmware boot signaling through `MTK_WED_SCR0`, WDMA descriptors through `struct mtk_wdma_desc`, and offload datapath setup through ring, interrupt, buffer manager, and RRO register constants.

## Risks
The header contains repeated macro names such as `MTK_WED_WPDMA_GLO_CFG_SW_RESET`, `MTK_WED_PCIE_CFG_BASE`, `MTK_WED_RTQM_Q_DBG_BYPASS`, and `MTK_WED_RX_BM_RX_DMAD`; duplicate definitions can hide drift if values ever diverge. Bitfield width accuracy is critical because these constants directly drive MMIO programming. Version-specific names are mixed into one header, so callers must guard use by hardware version.

## Test/Build Signals
Build signals include no macro redefinition warnings beyond identical definitions and successful inclusion from C files that already provide `BIT()`/`GENMASK()`. Runtime signals are hardware-facing: DMA ring index movement, interrupt masks, MIB counters, reset completion bits, and successful WO firmware dummy-register handshake.
