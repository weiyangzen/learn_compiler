# Research: sources/linux/drivers/clk/clk-cdce706.c

## Purpose
Implements an I2C/regmap clock driver for the TI CDCE706 programmable synthesizer, modeling its input mux, three PLLs, six dividers, and six output clocks.

## Important APIs/data structures
- `struct cdce706_dev_data` owns the I2C client, regmap, parent input clocks, and all `cdce706_hw_data` instances.
- `cdce706_reg_read()`, `cdce706_reg_write()`, and `cdce706_reg_update()` abstract the device’s register protocol.
- `cdce706_clkin_ops`, `cdce706_pll_ops`, `cdce706_divider_ops`, and `cdce706_clkout_ops` map hardware stages into CCF.
- `of_clk_cdce_get()` translates DT output indexes to `clkout[]` hardware clocks.

## Control flow
- `cdce706_probe()` verifies SMBus support, allocates driver state, initializes regmap, then registers clocks in topology order: clkin, PLLs, dividers, clkouts.
- Input registration resolves optional upstream parents from `"clk_in0"` and `"clk_in1"` and caches the current source selection from hardware.
- PLL determine/set paths compute rational approximations within chip limits and program split M/N fields plus FVCO range bits.
- Divider rate determination optionally searches for a better parent PLL rate when `CLK_SET_RATE_PARENT` is in effect.
- Output clocks mostly forward rate/parent requests to their selected divider and gate the hardware enable bit in `prepare/unprepare`.

## Dependencies
- I2C SMBus byte transactions and regmap.
- Generic rational approximation from `linux/rational.h`.
- Common clock framework registration and DT clock provider APIs.

## Integration points
- Binds to `compatible = "ti,cdce706"` and I2C ID `"cdce706"`.
- Exposes only output clocks through the OF provider; internal PLL/divider stages are managed as private topology.
- Can consume named parent clocks from the board description if available.

## Risks
- Clock-output `set_parent()` writes the raw `index` through the enable-bit mask update call, which is terse and easy to misread when debugging routing issues.
- Divider reparenting and rate search depend on a guessed global parent rate from `clkin[0]`, so unusual board wiring can reduce accuracy.
- Hardware state is mirrored into cached `mul`, `div`, `parent`, and `mux` fields during probe; external register changes would desynchronize software state.

## Test/build signals
- No unit tests are present in this file.
- Build/runtime signals are the regmap-backed I2C driver registration, OF clock provider creation, and successful debug logging of parsed divider/PLL state.
