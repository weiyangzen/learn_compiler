# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-ipq4019.h

## Purpose
Defines Qualcomm global clock-controller binding IDs for the SoC named in the filename, exposing PLLs, root clock generators, branch clocks, resets, and GDSC power domains where that controller supports them.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `__QCOM_CLK_IPQ4019_H__`. It exports 154 public `#define` constants. The main macro families are `reset` (36), `GCC_PCNOC` (13), `GCC_BLSP1` (12), `GCC_USB3` (6), `GCC_SNOC` (5), `GCC_USB2` (5). Numeric/domain summary: clocks: 0-75 across 76 macros; resets: 0-77 across 78 macros.

Representative exported IDs:
- clocks: `GCC_DUMMY_CLK`=0, `AUDIO_CLK_SRC`=1, `BLSP1_QUP1_I2C_APPS_CLK_SRC`=2, `GCC_FEPLL_WCSS5G_CLK`=73, `GCC_APSS_CPU_PLLDIV_CLK`=74, `GCC_PCNOC_AHB_CLK_SRC`=75
- resets: `WIFI0_CPU_INIT_RESET`=0, `WIFI0_RADIO_SRIF_RESET`=1, `WIFI0_RADIO_WARM_RESET`=2, `ESS_MAC4_ARES`=75, `ESS_MAC5_ARES`=76, `ESS_PSGMII_ARES`=77

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: the file has no internal section comments; structure is inferred from macro names and numeric grouping.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
clock, reset, and power-domain values may share numeric zero because they are consumed through different provider cells; treating the whole header as one global enum would be wrong; numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context; large flat ID tables are easy to misalign with driver arrays if a value is inserted without preserving existing ABI numbers. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-ipq4019.h`.
