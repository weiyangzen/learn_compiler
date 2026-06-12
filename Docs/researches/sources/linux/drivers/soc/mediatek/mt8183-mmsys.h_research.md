# Research: sources/linux/drivers/soc/mediatek/mt8183-mmsys.h

## Purpose
This header supplies MT8183 MMSYS routing and software reset offset definitions for the common MMSYS driver.

## Important APIs/Data Structures
The main data object is `mmsys_mt8183_routing_table`. It routes OVL0 to OVL_2L0, OVL_2L0 to RDMA0, OVL_2L1 to RDMA1, DITHER0 to DSI0, RDMA1 to DPI0, and RDMA0 to COLOR0. `MT8183_MMSYS_SW0_RST_B` gives the reset register base used by the shared reset controller.

## Control Flow
The header has no control flow. Routes are applied by the common connect/disconnect functions, while resets are controlled by `mtk_mmsys_reset_update()` using the reset offset and number of reset bits from MT8183 driver data.

## Dependencies
It depends on shared MMSYS route structures, DDP component identifiers, and bit macros. Runtime reset support depends on the reset-controller framework through `mtk-mmsys.c`.

## Integration Points
`mtk-mmsys.c` binds this table and reset offset to `"mediatek,mt8183-mmsys"`. The display DRM driver and reset consumers interact through MMSYS exported symbols and reset-controller operations.

## Risks
Routing values include simple integer selector values rather than named masks for every path, so hardware manual drift could be easy to miss. Reset offset mistakes can affect all clients that request MMSYS resets.

## Test/Build Signals
Build signal is successful `CONFIG_MTK_MMSYS` compilation. Runtime signals include display path bring-up for DSI/DPI and successful reset-controller lookup for MT8183 MMSYS reset IDs.
