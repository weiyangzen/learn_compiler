# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-ipq8074.h

## Purpose
Defines Qualcomm global clock-controller binding IDs for the SoC named in the filename, exposing PLLs, root clock generators, branch clocks, resets, and GDSC power domains where that controller supports them.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLOCK_IPQ_GCC_8074_H`. It exports 376 public `#define` constants. The main macro families are `GCC_NSS` (35), `GCC_BLSP1` (32), `GCC_PCIE0` (20), `GCC_NSSNOC` (19), `GCC_PCIE1` (16), `GCC_UNIPHY0` (15). Numeric/domain summary: clocks: 0-227 across 232 macros; resets: 0-145 across 142 macros; power domains: 0-1 across 2 macros.

Representative exported IDs:
- clocks: `GPLL0`=0, `GPLL0_MAIN`=1, `GCC_SLEEP_CLK_SRC`=2, `GCC_UBI0_CLKRST_CLAMP_ENABLE`=94, `GCC_UBI1_CORE_CLAMP_ENABLE`=99, `GCC_UBI1_CLKRST_CLAMP_ENABLE`=100
- resets: `GCC_BLSP1_BCR`=0, `GCC_BLSP1_QUP1_BCR`=1, `GCC_BLSP1_UART1_BCR`=2, `GCC_NSSPORT4_RESET`=143, `GCC_NSSPORT5_RESET`=144, `GCC_NSSPORT6_RESET`=145
- power domains: `USB0_GDSC`=0, `USB1_GDSC`=1

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: the file has no internal section comments; structure is inferred from macro names and numeric grouping.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
clock, reset, and power-domain values may share numeric zero because they are consumed through different provider cells; treating the whole header as one global enum would be wrong; numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context; large flat ID tables are easy to misalign with driver arrays if a value is inserted without preserving existing ABI numbers. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-ipq8074.h`.
