# Research: sources/linux/drivers/soc/mediatek/mt8188-mmsys.h

## Purpose
This header defines MT8188 VDOSYS0 and VDOSYS1 MMSYS routing, reset tables, and mixer-related register offsets for use by the shared MMSYS driver.

## Important APIs/Data Structures
Important data includes `mmsys_mt8188_vdo0_rst_tb`, `mmsys_mt8188_vdo1_rst_tb`, `mmsys_mt8188_routing_table`, and `mmsys_mt8188_vdo1_routing_table`. The reset tables map device-tree reset IDs to packed MMSYS reset numbers through `MMSYS_RST_NR()`. Routing covers OVL/RDMA/WDMA, DITHER/DSC/DSI/DP/MERGE, and VDO1 MDP RDMA to merge/mixer/display-output paths.

## Control Flow
The file is declarative. `mtk_mmsys_reset_update()` optionally remaps public reset IDs through the reset tables before writing the reset bank. Route tables are scanned by connect/disconnect helpers.

## Dependencies
It includes `<linux/soc/mediatek/mtk-mmsys.h>` and `<dt-bindings/reset/mt8188-resets.h>`, so it depends on public reset IDs matching the table indexes. It also relies on DDP component IDs and route validation from `MMSYS_ROUTE`.

## Integration Points
`mtk-mmsys.c` uses VDO0 data for `"mediatek,mt8188-vdosys0"` and VDO1 data for `"mediatek,mt8188-vdosys1"`. VPP SYS compatibles are handled separately as clock-only VPP systems in the same MMSYS driver.

## Risks
The VDO1 reset table spans multiple reset banks, so off-by-one mapping errors can reset unrelated blocks. Some routes use similarly named VDO0 and VDO1 selector registers, increasing maintenance risk when adding display pipelines.

## Test/Build Signals
Build requires `CONFIG_MTK_MMSYS` and the MT8188 reset binding header. Runtime signals include reset-controller registration with the expected number of resets, successful DSI/DP routing, and correct VDO1 mixer/merge behavior without underflow.
