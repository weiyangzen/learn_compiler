# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-apq8084.h

## Purpose
Defines Qualcomm global clock-controller binding IDs for the SoC named in the filename, exposing PLLs, root clock generators, branch clocks, resets, and GDSC power domains where that controller supports them.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_APQ_GCC_8084_H`. It exports 338 public `#define` constants. The main macro families are `GCC_BLSP1` (26), `GCC_BLSP2` (26), `GCC_QDSS` (13), `GCC_BIMC` (11), `GCC_PCIE` (10), `GCC_USB` (9). Numeric/domain summary: clocks: 0-333 across 334 macros; power domains: 0-3 across 4 macros.

Representative exported IDs:
- clocks: `GPLL0`=0, `GPLL0_VOTE`=1, `GPLL1`=2, `GCC_PCIE_1_PIPE_CLK`=331, `GCC_PCIE_1_SLV_AXI_CLK`=332, `GCC_MMSS_GPLL0_CLK_SRC`=333
- power domains: `USB_HS_HSIC_GDSC`=0, `PCIE0_GDSC`=1, `PCIE1_GDSC`=2, `USB30_GDSC`=3

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: gdscs.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
clock, reset, and power-domain values may share numeric zero because they are consumed through different provider cells; treating the whole header as one global enum would be wrong; numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context; large flat ID tables are easy to misalign with driver arrays if a value is inserted without preserving existing ABI numbers. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-apq8084.h`.
