# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-mdm9615.h

## Purpose
Defines Qualcomm global clock-controller binding IDs for the SoC named in the filename, exposing PLLs, root clock generators, branch clocks, resets, and GDSC power domains where that controller supports them.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_MDM_GCC_9615_H`. It exports 309 public `#define` constants. The main macro families are `SFAB_AHB` (8), `USB_HSIC` (8), `SPDM_CY` (8), `AFAB_AXI` (5), `SFAB_AXI` (5), `USB_HS1` (5). Numeric/domain summary: clocks: 0-309 across 309 macros.

Representative exported IDs:
- clocks: `AFAB_CLK_SRC`=0, `AFAB_CORE_CLK`=1, `SFAB_MSS_Q6_SW_A_CLK`=2, `USB_HS1_SYSTEM_CLK`=307, `EBI2_CLK`=308, `EBI2_AON_CLK`=309

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: the file has no internal section comments; structure is inferred from macro names and numeric grouping.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
large flat ID tables are easy to misalign with driver arrays if a value is inserted without preserving existing ABI numbers. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-mdm9615.h`.
