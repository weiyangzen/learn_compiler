# Research: sources/linux/drivers/soc/mediatek/mt8195-mmsys.h

## Purpose
This header defines MT8195 VDO0/VDO1 MMSYS route tables plus VPPSYS register and DCM-related constants used by the common MMSYS implementation.

## Important APIs/Data Structures
The main objects are `mmsys_mt8195_routing_table` and `mmsys_mt8195_vdo1_routing_table`. VDO0 routes cover OVL0/OVL1, RDMA, WDMA, DSC0/DSC1, DITHER0/DITHER1, MERGE0/MERGE5, DSI, DPI, and DP interfaces. VDO1 routes connect MDP RDMA inputs through merge blocks, ETHDR mixer, and DPI/DP outputs. VPPSYS constants such as `MT8195_SVPP2_BUF_BF_RSZ_SWITCH` and `MT8195_VPP1_HW_DCM_1ST_DIS0` support exported VPP resize/DCM helpers.

## Control Flow
The header is declarative. Runtime control is in `mtk-mmsys.c`, which scans route tables and writes the provided register masks/values, and uses the VPPSYS constants in VPP helper functions.

## Dependencies
The file depends on shared MMSYS route definitions, DDP component IDs, `BIT()`, and `GENMASK()`. It is included directly by `mtk-mmsys.c`.

## Integration Points
`mtk-mmsys.c` binds VDO0 routes to `"mediatek,mt8195-vdosys0"` and the deprecated `"mediatek,mt8195-mmsys"` compatible, VDO1 routes to `"mediatek,mt8195-vdosys1"`, and VPP constants to helper functions used by video processing drivers.

## Risks
The route table is large and many routes share the same selector registers with different masks. An incorrect mask can affect multiple output paths. Comments marked `NEED CONFIRM` are not in this header but related MT8195 PMIC data elsewhere shows the platform still has some confirm-required constants.

## Test/Build Signals
Build is covered by `CONFIG_MTK_MMSYS`. Runtime tests should cover VDO0 display outputs, VDO1 mixer/merge output, DSC bypass/compression paths, and exported VPP resize merge/DCM configuration.
