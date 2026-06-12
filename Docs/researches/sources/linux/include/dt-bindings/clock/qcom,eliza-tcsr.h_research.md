# Research: sources/linux/include/dt-bindings/clock/qcom,eliza-tcsr.h

## Purpose
Defines Qualcomm Eliza TCSR clock-reference enable IDs for HDMI, PCIe, UFS, USB2, and USB3 reference clocks.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_QCOM_TCSR_CC_ELIZA_H`. It exports 6 public `#define` constants. The main macro families are `TCSR_PCIE` (2), `TCSR_HDMI` (1), `TCSR_UFS` (1), `TCSR_USB2` (1), `TCSR_USB3` (1). Numeric/domain summary: clocks: 0-5 across 6 macros.

Representative exported IDs:
- clocks: `TCSR_HDMI_CLKREF_EN`=0, `TCSR_PCIE_0_CLKREF_EN`=1, `TCSR_PCIE_1_CLKREF_EN`=2, `TCSR_UFS_CLKREF_EN`=3, `TCSR_USB2_CLKREF_EN`=4, `TCSR_USB3_CLKREF_EN`=5

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: TCSR_CC clocks.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
the main risk is ABI drift: renumbering or reusing constants can break existing device trees. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,eliza-tcsr.h`.
