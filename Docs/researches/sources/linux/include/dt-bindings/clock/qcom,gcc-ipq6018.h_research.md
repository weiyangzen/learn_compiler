# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-ipq6018.h

## Purpose
Defines Qualcomm global clock-controller binding IDs for the SoC named in the filename, exposing PLLs, root clock generators, branch clocks, resets, and GDSC power domains where that controller supports them.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLOCK_IPQ_GCC_6018_H`. It exports 253 public `#define` constants. The main macro families are `GCC_NSS` (22), `GCC_BLSP1` (19), `GCC_WCSS` (14), `GCC_UNIPHY0` (12), `GCC_NSSNOC` (10), `GCC_LPASS` (8). Numeric/domain summary: clocks: 0-252 across 253 macros.

Representative exported IDs:
- clocks: `GPLL0`=0, `UBI32_PLL`=1, `GPLL6`=2, `QDSS_STM_CLK_SRC`=250, `QDSS_TRACECLKIN_CLK_SRC`=251, `GCC_NSSNOC_ATB_CLK`=252

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: the file has no internal section comments; structure is inferred from macro names and numeric grouping.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
large flat ID tables are easy to misalign with driver arrays if a value is inserted without preserving existing ABI numbers. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-ipq6018.h`.
