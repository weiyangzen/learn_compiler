# Research: sources/linux/include/dt-bindings/clock/qcom,apss-ipq.h

## Purpose
Defines Qualcomm IPQ APSS clock IDs for APCS alias, APSS PLL/core, and L3 PLL/core clocks used by CPU/interconnect consumers.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLOCK_QCA_APSS_IPQ6018_H`. It exports 8 public `#define` constants. The main macro families are `APCS_ALIAS0` (2), `APSS_SILVER` (2), `APSS_PLL` (1), `L3_PLL` (1), `L3_CLK` (1), `L3_CORE` (1). Numeric/domain summary: clocks: 0-7 across 8 macros.

Representative exported IDs:
- clocks: `APCS_ALIAS0_CLK_SRC`=0, `APCS_ALIAS0_CORE_CLK`=1, `APSS_PLL_EARLY`=2, `L3_PLL`=5, `L3_CLK_SRC`=6, `L3_CORE_CLK`=7

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: the file has no internal section comments; structure is inferred from macro names and numeric grouping.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
the main risk is ABI drift: renumbering or reusing constants can break existing device trees. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,apss-ipq.h`.
