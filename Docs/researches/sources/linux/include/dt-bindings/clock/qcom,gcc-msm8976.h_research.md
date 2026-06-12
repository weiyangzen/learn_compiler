# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-msm8976.h

## Purpose
Defines Qualcomm global clock-controller binding IDs for the SoC named in the filename, exposing PLLs, root clock generators, branch clocks, resets, and GDSC power domains where that controller supports them.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_MSM_GCC_8976_H`. It exports 225 public `#define` constants. The main macro families are `GCC_CAMSS` (42), `GCC_MDSS` (14), `GCC_BLSP1` (11), `GCC_BLSP2` (11), `GCC_GFX3D` (11), `reset` (11). Numeric/domain summary: clocks: 0-203 across 204 macros; resets: 0-10 across 11 macros; power domains: 0-9 across 10 macros.

Representative exported IDs:
- clocks: `GPLL0`=0, `GPLL2`=1, `GPLL3`=2, `GCC_GFX3D_TBU1_CLK`=201, `GCC_GFX3D_TCU_CLK`=202, `GCC_GFX3D_GTCU_AHB_CLK`=203
- resets: `RST_CAMSS_MICRO_BCR`=0, `RST_USB_HS_BCR`=1, `RST_QUSB2_PHY_BCR`=2, `RST_CAMSS_VFE1_BCR`=8, `RST_CAMSS_CPP_BCR`=9, `RST_MSS_BCR`=10
- power domains: `VENUS_GDSC`=0, `VENUS_CORE0_GDSC`=1, `VENUS_CORE1_GDSC`=2, `CPP_GDSC`=7, `OXILI_GX_GDSC`=8, `OXILI_CX_GDSC`=9

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: GCC block resets; GDSCs.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
clock, reset, and power-domain values may share numeric zero because they are consumed through different provider cells; treating the whole header as one global enum would be wrong; numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context; large flat ID tables are easy to misalign with driver arrays if a value is inserted without preserving existing ABI numbers. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-msm8976.h`.
