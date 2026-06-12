# Research: sources/linux/include/dt-bindings/clock/omap4.h

## Purpose
Maps OMAP4 clock-control register offsets to device-tree clock indices. It is a binding helper for TI PRCM/clkctrl nodes rather than a flat clock catalog.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `__DT_BINDINGS_CLK_OMAP4_H`. It exports 96 public `#define` constants. The main macro families are `OMAP4` (96). Numeric/domain summary: clkctrl indices: 32-416 across 96 macros.

Representative exported IDs:
- clkctrl indices: `OMAP4_CLKCTRL_OFFSET`=0x20, `OMAP4_MPU_CLKCTRL`=OMAP4_CLKCTRL_INDEX(0x20), `OMAP4_DSP_CLKCTRL`=OMAP4_CLKCTRL_INDEX(0x20), `OMAP4_COUNTER_32K_CLKCTRL`=OMAP4_CLKCTRL_INDEX(0x50), `OMAP4_KBD_CLKCTRL`=OMAP4_CLKCTRL_INDEX(0x78), `OMAP4_DEBUGSS_CLKCTRL`=OMAP4_CLKCTRL_INDEX(0x20)

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: mpuss clocks; tesla clocks; abe clocks; l4_ao clocks; l3_1 clocks; l3_2 clocks; ducati clocks; l3_dma clocks; l3_emif clocks; d2d clocks; l4_cfg clocks; l3_instr clocks; ivahd clocks; iss clocks; l3_dss clocks; l3_gfx clocks; l3_init clocks; l4_per clocks; l4_secure clocks; l4_wkup clocks; emu_sys clocks.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
the index macro subtracts the controller base offset; changing `*_CLKCTRL_OFFSET` would shift the ABI for every derived constant. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/omap4.h`.
