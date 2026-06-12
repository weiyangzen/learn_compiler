# Research: sources/linux/include/dt-bindings/clock/qcom,eliza-gcc.h

## Purpose
Defines Qualcomm Eliza global clock-controller IDs for system fabric, QUP, PCIe, USB, UFS, camera/video/GPU support clocks, power domains, and resets.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_QCOM_GCC_ELIZA_H`. It exports 195 public `#define` constants. The main macro families are `GCC_PCIE` (44), `GCC_QUPV3` (44), `GCC_UFS` (18), `GCC_USB3` (10), `GCC_USB30` (9), `GCC_QMIP` (7). Numeric/domain summary: clocks: 0-151 across 152 macros; power domains: 0-7 across 8 macros; resets: 0-34 across 35 macros.

Representative exported IDs:
- clocks: `GCC_AGGRE_NOC_PCIE_AXI_CLK`=0, `GCC_AGGRE_UFS_PHY_AXI_CLK`=1, `GCC_AGGRE_USB3_PRIM_AXI_CLK`=2, `GCC_VIDEO_AXI0_CLK`=149, `GCC_VIDEO_AXI1_CLK`=150, `GCC_VIDEO_XO_CLK`=151
- resets: `GCC_CAMERA_BCR`=0, `GCC_DISPLAY_BCR`=1, `GCC_GPU_BCR`=2, `GCC_VIDEO_AXI0_CLK_ARES`=32, `GCC_VIDEO_AXI1_CLK_ARES`=33, `GCC_VIDEO_BCR`=34
- power domains: `GCC_PCIE_0_GDSC`=0, `GCC_PCIE_0_PHY_GDSC`=1, `GCC_PCIE_1_GDSC`=2, `GCC_UFS_PHY_GDSC`=5, `GCC_USB30_PRIM_GDSC`=6, `GCC_USB3_PHY_GDSC`=7

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: GCC clocks; GCC power domains; GCC resets.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
clock, reset, and power-domain values may share numeric zero because they are consumed through different provider cells; treating the whole header as one global enum would be wrong; numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context; large flat ID tables are easy to misalign with driver arrays if a value is inserted without preserving existing ABI numbers. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,eliza-gcc.h`.
