# Research: sources/linux/drivers/soc/mediatek/mt8186-mmsys.h

## Purpose
This header defines MT8186 MMSYS display routing, DPI output format fields, OVL control bits, and the software reset register offset.

## Important APIs/Data Structures
`mmsys_mt8186_routing_table` is the primary data structure. It covers OVL0/RDMA0/COLOR0, DITHER0/DSI0, OVL_2L0/RDMA1, and RDMA1/DPI0 routes. The file also defines `MT8186_MMSYS_DPI_OUTPUT_FORMAT` and format values used by `mtk_mmsys_ddp_dpi_fmt_config()`.

## Control Flow
The routing table is consumed by the common route scan. DPI format control is applied by shared MMSYS code that writes `MT8186_DPI_FORMAT_MASK` with one of the MT8186 format values. Reset operations use `MT8186_MMSYS_SW0_RST_B`.

## Dependencies
The file depends on shared MMSYS structures and DDP IDs. The DPI format constants bridge to public constants in the Linux MediaTek MMSYS API used by display output code.

## Integration Points
`mtk-mmsys.c` selects this data for `"mediatek,mt8186-mmsys"`. The table also indirectly supports DRM component graph setup, CMDQ-backed writes when available, and reset-controller consumers.

## Risks
Routes often require paired MOUT and SEL_IN writes; missing either half can leave the path partially configured. DPI format constants are hardware-specific but are selected through a generic MMSYS helper, so unsupported formats fall back to RGB888 DDR.

## Test/Build Signals
Compile under `CONFIG_MTK_MMSYS`. Runtime validation should exercise DSI0 and DPI0 paths, OVL blend/background controls, and the DPI format helper for RGB888/RGB565 SDR/DDR modes.
