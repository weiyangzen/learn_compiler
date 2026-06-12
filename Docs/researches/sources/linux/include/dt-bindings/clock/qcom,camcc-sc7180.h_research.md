# Research: sources/linux/include/dt-bindings/clock/qcom,camcc-sc7180.h

## Purpose
Defines Qualcomm camera clock-controller binding IDs for the SoC named in the filename, including camera PLLs, CSI/CSIPHY timers, CCI, IFE/IPE/BPS, Titan, resets, and GDSC power domains where present.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_QCOM_CAM_CC_SC7180_H`. It exports 106 public `#define` constants. The main macro families are `CAM_CC` (101), `GDSC` (5). Numeric/domain summary: clocks: 0-78 across 79 macros; power domains: 0-4 across 5 macros; resets: 0-21 across 22 macros.

Representative exported IDs:
- clocks: `CAM_CC_PLL2_OUT_EARLY`=0, `CAM_CC_PLL0`=1, `CAM_CC_PLL1`=2, `CAM_CC_SLOW_AHB_CLK_SRC`=76, `CAM_CC_SOC_AHB_CLK`=77, `CAM_CC_SYS_TMR_CLK`=78
- resets: `CAM_CC_BPS_BCR`=0, `CAM_CC_CAMNOC_BCR`=1, `CAM_CC_CCI_0_BCR`=2, `CAM_CC_MCLK3_BCR`=19, `CAM_CC_MCLK4_BCR`=20, `CAM_CC_TITAN_TOP_BCR`=21
- power domains: `BPS_GDSC`=0, `IFE_0_GDSC`=1, `IFE_1_GDSC`=2, `IPE_0_GDSC`=3, `TITAN_TOP_GDSC`=4

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: CAM_CC clocks; CAM_CC power domains; CAM_CC resets.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
clock, reset, and power-domain values may share numeric zero because they are consumed through different provider cells; treating the whole header as one global enum would be wrong; numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,camcc-sc7180.h`.
