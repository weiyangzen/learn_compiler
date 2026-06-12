# Research: sources/linux/include/dt-bindings/clock/omap5.h

## Purpose
Maps OMAP5 clock-control register offsets to device-tree clock indices for PRCM/clkctrl consumers across MPU, DSP, ABE, L3/L4, IVA, DSS, GPU, and wakeup domains.

## Important APIs/Data Structures
This is a preprocessor binding header guarded by `__DT_BINDINGS_CLK_OMAP5_H`. It exports 86 public `#define` constants. The main macro families are `OMAP5` (86). Numeric/domain summary: clkctrl indices: 32-416 across 86 macros.

Representative exported IDs:
- clkctrl indices: `OMAP5_CLKCTRL_OFFSET`=0x20, `OMAP5_MPU_CLKCTRL`=OMAP5_CLKCTRL_INDEX(0x20), `OMAP5_MMU_DSP_CLKCTRL`=OMAP5_CLKCTRL_INDEX(0x20), `OMAP5_TIMER1_CLKCTRL`=OMAP5_CLKCTRL_INDEX(0x40), `OMAP5_COUNTER_32K_CLKCTRL`=OMAP5_CLKCTRL_INDEX(0x50), `OMAP5_KBD_CLKCTRL`=OMAP5_CLKCTRL_INDEX(0x78)

## Control Flow
There is no runtime control flow. Build-time flow is limited to the include guard and macro expansion by C sources, DTS preprocessing, and binding examples. For OMAP clkctrl headers, `*_CLKCTRL_INDEX(offset)` computes a register-relative index by subtracting the fixed `*_CLKCTRL_OFFSET`; for the other headers, consumers receive literal integer IDs.

## Dependencies
No C headers are included; this header depends only on the C preprocessor include guard. The semantic dependency is on the matching clock/reset/power-domain provider driver and device-tree binding text that agree with these integer IDs. Section hints in this file: mpu clocks; dsp clocks; abe clocks; l3main1 clocks; l3main2 clocks; ipu clocks; dma clocks; emif clocks; l4cfg clocks; l3instr clocks; l4per clocks; l4_secure clocks; iva clocks; dss clocks; gpu clocks; l3init clocks; wkupaon clocks.

## Integration Points
Device-tree nodes include this header and pass these constants in `clocks`, reset, or power-domain specifiers to the provider named by the SoC/controller filename. Kernel clock-controller drivers use the same IDs as array indexes or registration IDs, so the header is the shared ABI between DTS files and C provider tables.

## Risks
the index macro subtracts the controller base offset; changing `*_CLKCTRL_OFFSET` would shift the ABI for every derived constant. A compiler or binding generator should preserve macro names, values, and provider-domain separation exactly, including gaps and repeated local values.

## Test/Build Signals
Useful signals are preprocessor success for any DTS/C file including this header, `dtbs_check` coverage for nodes using these constants, and provider-driver build coverage that references the same IDs. For generated analysis, verify the report count against the 46-file work item and confirm every report starts with `# Research: sources/linux/include/dt-bindings/clock/omap5.h`.
