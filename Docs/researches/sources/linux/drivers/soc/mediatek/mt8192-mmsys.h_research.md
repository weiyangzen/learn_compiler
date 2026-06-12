# Research: sources/linux/drivers/soc/mediatek/mt8192-mmsys.h

## Purpose
This header provides MT8192-specific MMSYS route definitions for display path programming.

## Important APIs/Data Structures
`mmsys_mt8192_routing_table` contains routes for OVL_2L0 to RDMA0, OVL_2L2 to RDMA4, DITHER0 to DSI0, CCORR to AAL0, RDMA0 to COLOR0, and OVL0 to OVL_2L0 blend/background control. Register constants include `MT8192_MMSYS_OVL_MOUT_EN`, `MT8192_DISP_RDMA0_SEL_IN`, and `MT8192_DISP_CCORR0_SOUT_SEL`.

## Control Flow
There is no code flow in the header. The shared MMSYS driver applies route table entries when display components are connected or disconnected.

## Dependencies
It depends on the common MMSYS route type, DDP component identifiers, and bit macros. Reset support for MT8192 is supplied in `mtk-mmsys.c` using a reset offset from the MT8186 header.

## Integration Points
`mtk-mmsys.c` attaches this table to `"mediatek,mt8192-mmsys"`. The route definitions integrate with MediaTek DRM component graph setup.

## Risks
MT8192 uses mixed OVL, OVL_2L, RDMA, and post-processing routes; incomplete route coverage may affect only certain display paths and be hard to detect in a single-panel test. Shared reset offset reuse is a point to check against hardware documentation.

## Test/Build Signals
Compile under `CONFIG_MTK_MMSYS`. Runtime validation should include DSI0 and RDMA4-related routes where hardware and device tree expose those paths.
