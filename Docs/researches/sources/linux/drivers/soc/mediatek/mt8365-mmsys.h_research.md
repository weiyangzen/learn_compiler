# Research: sources/linux/drivers/soc/mediatek/mt8365-mmsys.h

## Purpose
This header provides MT8365 MMSYS routing constants and a route table for the shared MediaTek MMSYS driver.

## Important APIs/Data Structures
`mt8365_mmsys_routing_table` maps OVL0 to RDMA0, RDMA0 to COLOR0, COLOR0 to CCORR, DITHER0 to DSI0, RDMA0 through RSZ0 selection, and RDMA1 to DPI0/LVDS clock selection. `MT8365_DISP_MS_IN_OUT_MASK` is reused across several selector registers.

## Control Flow
The header has no runtime code. The shared MMSYS connect/disconnect helpers perform a linear scan over the route table and program matching register fields.

## Dependencies
It depends on shared MMSYS data types, DDP component identifiers, and Linux bitfield macros. The LVDS-related route assumes the corresponding display output path exists in the device tree and display stack.

## Integration Points
`mtk-mmsys.c` assigns this table to `"mediatek,mt8365-mmsys"`. MediaTek DRM display code triggers the route programming through MMSYS exported functions.

## Risks
The file defines `MT8365_DPI0_SEL_IN_RDMA1` twice with the same value, which is harmless for compilation but a maintenance smell. Route values of zero are valid selector values, so reviewers must avoid treating them as absent configuration.

## Test/Build Signals
Compile through `CONFIG_MTK_MMSYS`. Runtime signals include functional DSI0 and DPI0/LVDS display paths on MT8365 and no unexpected display mux state after disconnect/reconnect.
