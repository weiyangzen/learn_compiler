# Research: sources/linux/drivers/soc/mediatek/mt8167-mmsys.h

## Purpose
This header provides MT8167-specific MMSYS display routing constants and a routing table consumed by the shared MediaTek MMSYS driver.

## Important APIs/Data Structures
The central structure is `mt8167_mmsys_routing_table`, an array of `struct mtk_mmsys_routes`. It is built with `MMSYS_ROUTE(...)` entries for OVL0 to COLOR0, DITHER0 to RDMA0, and RDMA0 to DSI0 paths. Register offsets include `MT8167_DISP_REG_CONFIG_DISP_OVL0_MOUT_EN`, `MT8167_DISP_REG_CONFIG_DISP_DITHER_MOUT_EN`, and output/input selector offsets for COLOR0, DSI0, and RDMA0.

## Control Flow
There is no executable control flow. At runtime, `mtk_mmsys_ddp_connect()` and `mtk_mmsys_ddp_disconnect()` scan this table through the MT8167 driver data and apply matching route masks and values.

## Dependencies
The file depends on `struct mtk_mmsys_routes`, `MMSYS_ROUTE`, and DDP component identifiers from the shared MMSYS headers included by `mtk-mmsys.c`.

## Integration Points
`mtk-mmsys.c` assigns this table to `mt8167_mmsys_driver_data`, which is selected by the `"mediatek,mt8167-mmsys"` compatible. DRM display path setup then uses the exported MMSYS helpers.

## Risks
The route table encodes hardware register addresses and bit values directly; an incorrect selector value can silently misroute display pipelines. The table is small, so missing alternate display paths would simply never be programmed by the shared MMSYS route scan.

## Test/Build Signals
Compile coverage comes from `CONFIG_MTK_MMSYS`. Runtime validation requires an MT8167 device tree using the MMSYS compatible and a display path that exercises OVL0/COLOR0/RDMA0/DSI0 routing.
