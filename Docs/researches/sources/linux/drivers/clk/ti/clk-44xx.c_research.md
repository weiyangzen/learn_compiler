# Research: sources/linux/drivers/clk/ti/clk-44xx.c

## Purpose
This file contains the OMAP4 clockctrl register descriptions plus OMAP4-specific boot initialization that programs important DPLLs and exports a large set of legacy clock aliases.

## Important APIs/Data Structures
- `omap4_clkctrl_data[]` is the main address map used by the generic TI clockctrl layer.
- The many `omap_clkctrl_reg_data`, `omap_clkctrl_bit_data`, and `omap_clkctrl_div_data` arrays describe ABE, L3/L4, ISS, DSS, GPU, USB, timer, GPIO, debug, and security clock blocks.
- `omap44xx_clks[]` provides many legacy aliases, especially for hwmod compatibility.
- Constants `OMAP4_DPLL_ABE_DEFFREQ` and `OMAP4_DPLL_USB_DEFFREQ` capture required boot-time target frequencies.

## Control Flow
Most of the file is declarative clock topology. The active logic lives in `omap4xxx_dt_clk_init()`:
1. Registers aliases.
2. Disables autoidle.
3. Adds legacy aliases.
4. Locks the USB DPLL to `960 MHz` so the L3INIT power domain can enter retention safely.
5. Reparents the ABE DPLL reference to `sys_32k_ck` and locks the ABE DPLL to `98.304 MHz` to avoid OMAP4460 low-power-state issues and audio problems.

The remainder of the file feeds the TI generic clockctrl code with parent/gate/mux/divider metadata.

## Dependencies
- TI clockctrl infrastructure and alias helpers.
- DT bindings from `dt-bindings/clock/omap4.h`.
- Legacy `clk_get_sys()` lookup names for DPLL programming.

## Integration Points
- One of the largest SoC-data providers in the TI clock tree; many OMAP4 peripheral drivers depend on the aliases and clockctrl descriptions here.
- Explicitly bridges to power-management behavior through the USB DPLL retention workaround and to audio stability through ABE DPLL setup.

## Risks
- The file is large and stringly typed, so alias regressions and parent-name mismatches are easy to introduce.
- Boot-time DPLL programming is hardware sensitive; changing target rates or parent choices can break retention, audio, or USB behavior without compile-time warnings.
- Some aliases exist only for legacy hwmod users, so cleanup work must coordinate with the rest of the OMAP platform stack.

## Test/Build Signals
- Build signal is successful OMAP4 compilation and linkage of the large data tables.
- Runtime signals are successful DPLL programming, no retention issues in L3INIT, and working audio/USB subsystems.
- There are no explicit tests in the file.
