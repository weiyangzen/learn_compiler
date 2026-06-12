# Research: sources/linux/include/dt-bindings/clock/qcom,eliza-dispcc.h

## Purpose
Defines Qualcomm display clock-controller binding IDs for the SoC named in the filename, covering MDSS, DSI/DP/eDP byte/link/pixel paths, PLLs, resets, and MDSS GDSC power domains where present.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_QCOM_ELIZA_DISP_CC_H`. It exports 103 public `#define` constants. The main macro families are `DISP_CC` (101), `GDSC` (2). Numeric/domain summary: clocks: 0-97 across 97 macros; power domains: 0-80 across 3 macros; resets: 0-2 across 3 macros.

Representative exported IDs:
- clocks: `DISP_CC_PLL0`=0, `DISP_CC_PLL1`=1, `DISP_CC_PLL2`=2, `DISP_CC_SLEEP_CLK_SRC`=95, `DISP_CC_XO_CLK`=96, `DISP_CC_XO_CLK_SRC`=97
- resets: `DISP_CC_MDSS_CORE_BCR`=0, `DISP_CC_MDSS_CORE_INT2_BCR`=1, `DISP_CC_MDSS_RSCC_BCR`=2
- power domains: `DISP_CC_MDSS_NON_GDSC_AHB_CLK`=80, `MDSS_GDSC`=0, `MDSS_INT2_GDSC`=1

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: DISP_CC clocks; DISP_CC resets; DISP_CC GDSCR.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
clock, reset, and power-domain values may share numeric zero because they are consumed through different provider cells; treating the whole header as one global enum would be wrong; numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,eliza-dispcc.h`.
