# Research: sources/linux/drivers/clk/davinci/da8xx-cfgchip.c

## Purpose
This file implements CFGCHIP-backed clocks for DA8xx/DA850 parts: simple gates, two-parent muxes, and the special USB PHY 48 MHz clocks. It exposes them through either legacy `clkdev` aliases or DT clock providers, depending on how the device is instantiated.

## Important APIs/Data Structures
- `struct da8xx_cfgchip_gate_clk_info` and `struct da8xx_cfgchip_mux_clk_info` describe register offsets, masks, names, and parents.
- `struct da8xx_cfgchip_gate_clk`, `struct da8xx_cfgchip_mux_clk`, `struct da8xx_usb0_clk48`, and `struct da8xx_usb1_clk48` carry runtime state.
- Core registration helpers are `da8xx_cfgchip_gate_clk_register()`, `da8xx_cfgchip_mux_clk_register()`, `da8xx_cfgchip_register_usb0_clk48()`, and `da8xx_cfgchip_register_usb1_clk48()`.

## Control Flow
- Simple gate clocks use regmap bit writes for enable/disable and optional `recalc_rate()` for the divide-by-4.5 clock.
- Mux clocks translate parent indexes to CFGCHIP selector bits and expose `set_parent()`/`get_parent()`.
- USB0 clock preparation temporarily prepares the PSC `fck`, powers and locks the PHY PLL, polls `CFGCHIP2_PHYCLKGD`, then releases the temporary enable.
- Probe resolves the init callback from OF match data or platform IDs, acquires the parent syscon regmap, and invokes the specific registration routine.

## Dependencies
- Depends on `regmap`, `syscon`, platform device APIs, OF clock provider helpers, and DA8xx CFGCHIP register definitions from the MFD headers.
- Uses generic CCF registration helpers and `clkdev` alias registration.

## Integration Points
- Registers legacy aliases such as `"tbclk"` for PWM blocks, `"async1"`/`"async3"` for PSC consumers, and `"usb0_clk48"`/`"usb1_clk48"` for the USB PHY driver.
- DT mode uses `devm_of_clk_add_hw_provider()` or onecell providers for direct phandle consumers.
- `postcore_initcall()` ordering is deliberate because PSC drivers depend on `async3` being available first.

## Risks
- USB clock enable sequencing depends on correct parent choice and PHY status polling; a wrong parent rate returns `0` from `recalc_rate()` and can break consumers.
- Some parents are hard-coded for non-DT systems, so mismatched board wiring is hard to represent without DT.
- Probe can fail if the parent CFGCHIP syscon is absent or deferred.

## Test/Build Signals
- Build coverage is driven by DA8xx/DA850 enablement through the DaVinci Makefile.
- Runtime signals include successful `clk_set_parent()` defaults for `async3` and USB PHY clocks, plus absence of probe warnings for missing parents or regmaps.
- The file exports no symbols; validation is through successful platform-driver binding and clock-provider registration.
