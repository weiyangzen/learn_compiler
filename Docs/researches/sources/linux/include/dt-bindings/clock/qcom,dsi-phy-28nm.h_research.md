# Research: sources/linux/include/dt-bindings/clock/qcom,dsi-phy-28nm.h

## Purpose
Defines the two exported Qualcomm 28nm DSI PHY PLL clocks: byte and pixel PLL outputs.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_QCOM_DSI_PHY_28NM_H`. It exports 2 public `#define` constants. The main macro families are `DSI_BYTE` (1), `DSI_PIXEL` (1). Numeric/domain summary: clocks: 0-1 across 2 macros.

Representative exported IDs:
- clocks: `DSI_BYTE_PLL_CLK`=0, `DSI_PIXEL_PLL_CLK`=1

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: the file has no internal section comments; structure is inferred from macro names and numeric grouping.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
the main risk is ABI drift: renumbering or reusing constants can break existing device trees. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,dsi-phy-28nm.h`.
