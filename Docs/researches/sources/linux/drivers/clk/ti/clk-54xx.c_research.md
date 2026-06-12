# Research: sources/linux/drivers/clk/ti/clk-54xx.c

## Purpose
This file provides the OMAP5 clockctrl register descriptions and the OMAP5 boot-time initialization sequence for critical ABE and USB DPLLs.

## Important APIs/Data Structures
- `omap5_clkctrl_data[]` maps register base addresses to the corresponding `omap_clkctrl_reg_data` arrays used by the generic TI clockctrl code.
- The data tables describe OMAP5 ABE, L3/L4, IVA, DSS, GPU, MMC, USB, SATA, timer, GPIO, and wakeup clock blocks, often with embedded mux/divider/gate bit descriptions.
- `omap54xx_clks[]` provides alias exports for timer sources, GPIO debounce clocks, McBSP clocks, MMC clocks, SATA, USB HS/SS clocks, and UTMI sources.
- Constants `OMAP5_DPLL_ABE_DEFFREQ` and `OMAP5_DPLL_USB_DEFFREQ` define the required initialization rates.

## Control Flow
`omap5xxx_dt_clk_init()` is the main runtime sequence:
1. Registers aliases.
2. Disables autoidle.
3. Adds legacy aliases.
4. Reparents `abe_dpll_clk_mux` and `abe_dpll_bypass_clk_mux` to `sys_32k_ck` so the ABE DPLL can lock reliably, including across warm reboot when ABE timers are used.
5. Programs `dpll_abe_ck` to `98.304 MHz` and `dpll_abe_m2x2_ck` to twice that.
6. Programs `dpll_usb_ck` to `960 MHz` and `dpll_usb_m2_ck` to half that.

The rest of the file is structured metadata consumed by the generic clockctrl layer.

## Dependencies
- TI clockctrl and alias infrastructure.
- DT bindings from `dt-bindings/clock/omap5.h`.
- Legacy string-based clock lookups for DPLL programming.

## Integration Points
- Supplies the OMAP5-specific clockctrl map for the shared TI clock code.
- Encodes critical ABE and USB boot-time rate/parent configuration that other OMAP5 subsystems implicitly rely on.
- Maintains alias compatibility for older consumers that do not use direct DT clock phandles.

## Risks
- The warm-reboot ABE workaround depends on both the main and bypass mux parents being moved to `sys_32k_ck`; partial changes can create hard-to-debug lock failures.
- The file contains a large amount of declarative register metadata, so address or parent-name mistakes will likely fail only on specific peripherals.
- Boot-time DPLL programming errors may surface later as audio, timer, SATA, or USB instability.

## Test/Build Signals
- Build signal is successful OMAP5 compilation with the shared TI clockctrl framework.
- Runtime signals are successful DPLL programming, no warm-reboot ABE lock failures, and correct USB clocking.
- No dedicated tests are present.
