# Research: sources/linux/include/dt-bindings/clock/pistachio-clk.h

## Purpose
Defines Imagination Pistachio clock provider IDs across PLLs, fixed factors, gates, dividers, muxes, peripheral clocks, system clocks, and external inputs.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `_DT_BINDINGS_CLOCK_PISTACHIO_H`. It exports 149 public `#define` constants. The main macro families are `PERIPH_CLK` (35), `SYS_CLK` (24), `CLK_RPU` (14), `CLK_BT` (11), `CLK_AUDIO` (9), `CLK_WIFI` (9). Numeric/domain summary: clocks: 0-113 across 149 macros.

Representative exported IDs:
- clocks: `CLK_MIPS_PLL`=0, `CLK_AUDIO_PLL`=1, `CLK_RPU_V_PLL`=2, `EXT_CLK_AUDIO_IN`=0, `EXT_CLK_ENET_IN`=1, `EXT_CLK_NR_CLKS`=2

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: PLLs; Fixed-factor clocks; Gate clocks; Divider clocks; Mux clocks; Peripheral gate clocks; Peripheral divider clocks; System gate clocks; Gates for external input clocks.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
numeric IDs repeat across local namespaces or provider domains, so consumers must use the matching phandle/provider context; sentinel count constants such as `*_NR_CLKS` or `CLK_MAX` must stay aligned with the provider arrays. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/pistachio-clk.h`.
