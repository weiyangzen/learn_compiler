# Research: sources/linux/drivers/soc/mediatek/mt8173-mmsys.h

## Purpose
This header describes MT8173 MMSYS routing register offsets, bit definitions, and the SoC-specific route table used by the common MMSYS driver.

## Important APIs/Data Structures
`mt8173_mmsys_routing_table` maps display components such as OVL0, OVL1, OD0, GAMMA, RDMA0, RDMA1, UFOE, DSI0, and DPI0. Register constants cover MOUT, SOUT, and SEL_IN registers. The route entries use shared constants such as `RDMA1_SOUT_MASK` plus MT8173-local masks and values.

## Control Flow
The file is declarative. Runtime routing occurs when the MMSYS driver scans the table for matching `from_comp` and `to_comp` pairs and writes the associated value into the masked register field.

## Dependencies
It depends on common MMSYS route infrastructure and DDP component IDs. The `BIT()` and `GENMASK()` macros must be available through the inclusion chain.

## Integration Points
`mtk-mmsys.c` uses this table for both `mt8173_mmsys_driver_data` and `mt6795_mmsys_driver_data`. That makes this header an integration point for two compatibles: `"mediatek,mt8173-mmsys"` and `"mediatek,mt6795-mmsys"`.

## Risks
The header includes entries where the selected value is `0` to indicate an input/output choice; these rely on the mask being correct so disconnect operations and connect writes do the intended thing. Reuse by MT6795 increases the blast radius of changes.

## Test/Build Signals
The table is compiled when `CONFIG_MTK_MMSYS` is enabled. Runtime signals are successful DSI0 and DPI0 display paths on MT8173 or MT6795 without route-related blank display or underflow errors.
