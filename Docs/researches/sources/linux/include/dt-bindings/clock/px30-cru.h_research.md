# Research: sources/linux/include/dt-bindings/clock/px30-cru.h

## Purpose
Defines Rockchip PX30 CRU and PMUCRU clock IDs plus soft-reset IDs used by device-tree clock and reset specifiers.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLK_ROCKCHIP_PX30_H`. It exports 350 public `#define` constants. The main macro families are `SRST` (178), `SCLK` (80), `PCLK` (37), `HCLK` (25), `ACLK` (18), `PLL` (5). Numeric/domain summary: clocks: 1-353 across 172 macros; resets: 0-191 across 178 macros.

Representative exported IDs:
- clocks: `PLL_APLL`=1, `PLL_DPLL`=2, `PLL_CPLL`=3, `XIN24M_DIV`=12, `PCLK_GPIO0_PMU`=20, `PCLK_UART0_PMU`=21
- resets: `SRST_CORE0_PO`=0, `SRST_CORE1_PO`=1, `SRST_CORE2_PO`=2, `SRST_SGRF_P`=185, `SRST_GRF_P`=186, `SRST_I2S0_RX`=191

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: core clocks; sclk gates (special clocks); dclk gates; aclk gates; hclk gates; pclk gates; pmu-clocks indices; soft-reset indices.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
clock, reset, and power-domain values may share numeric zero because they are consumed through different provider cells; treating the whole header as one global enum would be wrong; numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context; large flat ID tables are easy to misalign with driver arrays if a value is inserted without preserving existing ABI numbers. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/px30-cru.h`.
