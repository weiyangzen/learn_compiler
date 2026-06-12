# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-msm8917.h

## Purpose
Defines Qualcomm global clock-controller binding IDs for the SoC named in the filename, exposing PLLs, root clock generators, branch clocks, resets, and GDSC power domains where that controller supports them.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_MSM_GCC_8917_H`. It exports 198 public `#define` constants. The main macro families are `GCC_CAMSS` (42), `GCC_BLSP1` (9), `GCC_BLSP2` (9), `MSM8937_GCC` (9), `GDSC` (9), `GCC_MDSS` (8). Numeric/domain summary: clocks: 0-182 across 183 macros; resets: 0-5 across 6 macros; power domains: 0-8 across 9 macros.

Representative exported IDs:
- clocks: `APSS_AHB_CLK_SRC`=0, `BLSP1_QUP2_I2C_APPS_CLK_SRC`=1, `BLSP1_QUP2_SPI_APPS_CLK_SRC`=2, `MSM8937_GCC_OXILI_AON_CLK`=180, `MSM8937_GCC_OXILI_TIMER_CLK`=181, `MSM8940_GCC_IPA_TBU_CLK`=182
- resets: `GCC_CAMSS_MICRO_BCR`=0, `GCC_MSS_BCR`=1, `GCC_QUSB2_PHY_BCR`=2, `GCC_USB_HS_BCR`=3, `GCC_USB2_HS_PHY_ONLY_BCR`=4, `GCC_MDSS_BCR`=5
- power domains: `CPP_GDSC`=0, `JPEG_GDSC`=1, `MDSS_GDSC`=2, `VFE0_GDSC`=6, `VFE1_GDSC`=7, `MSM8937_OXILI_CX_GDSC`=8

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: Clocks; Addtional MSM8937-specific clocks; GCC block resets; GDSCs; Additional MSM8937-specific GDSCs.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
clock, reset, and power-domain values may share numeric zero because they are consumed through different provider cells; treating the whole header as one global enum would be wrong; numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context; large flat ID tables are easy to misalign with driver arrays if a value is inserted without preserving existing ABI numbers. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-msm8917.h`.
