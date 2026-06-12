# Research: sources/linux/include/dt-bindings/memory/mediatek,mt6893-memory-port.h

## Purpose
This header is the MediaTek MT6893 MediaTek memory-port binding map. It assigns symbolic names to SMI local-arbiter and IOMMU/M4U ports so DTS `iommus` or memory-port properties can identify each multimedia, camera, video, display, or infra master.

## Important APIs/Data Structures
The file exports 219 macros. It defines about 219 port constants and 0 larb/SMI identifiers across larbs 0 through 20; representative symbols are `M4U_PORT_L0_DISP_POSTMASK0`, `M4U_PORT_L0_MDP_RDMA4`, `M4U_PORT_L0_OVL_RDMA0_HDR`, `M4U_PORT_L0_OVL_2L_RDMA1_HDR`, `M4U_PORT_L0_OVL_2L_RDMA3_HDR`, `M4U_PORT_L0_OVL_RDMA0`, `M4U_PORT_L0_OVL_2L_RDMA1`, `M4U_PORT_L0_OVL_2L_RDMA3`, `M4U_PORT_L20_IPE_FDVT_WRA_DISP`, `M4U_PORT_L20_IPE_FDVT_WRB_DISP`, `M4U_PORT_L20_IPE_RSC_RDMA0_DISP`, `M4U_PORT_L20_IPE_RSC_WDMA_DISP`, among 219 exported constants/macros. Most port values are built with `MTK_M4U_ID(larb, port)` from the shared MediaTek helper, while newer infra/peripheral ports may use dedicated infra IDs.

## Control Flow
There is no executable code. DTS files include this header, dtc expands the symbolic port names into packed larb/port IDs, and the MediaTek IOMMU plus SMI drivers decode those IDs while attaching devices and configuring translation/protection for each master.

## Dependencies
This header depends on `<dt-bindings/memory/mtk-memory-port.h>` when it uses the shared `MTK_M4U_ID()` encoding. Its semantic dependencies are the MediaTek MT6893 SMI larb topology, IOMMU hardware blocks, and driver tables that expect these packed IDs.

## Integration Points
The constants connect MediaTek MT6893 display, MDP, camera, image, video encode/decode, WPE/IPE, CCU/APU or infra masters to Linux IOMMU domains through device-tree `iommus` specifiers. They also support fault reporting because decoded larb/port IDs map faults back to named hardware clients.

## Risks
The encoded values are SoC-specific ABI. A wrong larb number, duplicated port ID, or copy from a related MediaTek SoC can attach a device to the wrong IOMMU port or make faults impossible to diagnose. For headers documenting address-region constraints, placing ports from one larb across incompatible IOVA regions can violate hardware limitations.

## Test/Build Signals
Run dtc and `make dtbs_check` for MediaTek MT6893 DTS files using these constants. Runtime validation should check IOMMU probe, SMI larb probe, DMA from display/camera/video clients, and IOMMU fault logs showing the expected larb and port names under fault injection.
