# Research: sources/linux/drivers/clk/clk-si5351.c

## Purpose
This file implements the Linux common-clock driver for Skyworks/Silicon Labs Si5351A/B/C clock generators. It models the device as input gates, two PLL domains, up to eight multisynth dividers, and up to eight output clocks, with device-tree-driven parent selection and initial output programming.

## Important APIs and data structures
- `struct si5351_driver_data` owns the I2C client, regmap, parent input handles, two PLL `clk_hw`s, dynamic multisynth/output arrays, and the detected chip variant.
- `struct si5351_hw_data` is the reusable wrapper for PLLs, multisynths, and outputs; it stores `clk_hw`, cached parameters, driver backpointer, and hardware index.
- `struct si5351_parameters` caches the hardware register form `p1/p2/p3` used by PLL and multisynth fractional equations.
- Register helpers `si5351_reg_read()`, `si5351_bulk_read()`, `si5351_reg_write()`, `si5351_bulk_write()`, and `si5351_set_bits()` centralize regmap access.
- `si5351_read_parameters()` and `si5351_write_parameters()` translate between register layout and cached `p1/p2/p3`, handling the special integer-only format of multisynth6/7.
- Clock ops are split by function: xtal/clkin input fanout gates, PLL rate and parent ops, multisynth divider ops, and output divider/enable ops.

## Control flow
- `si5351_i2c_probe()` determines the variant from match data, parses DT into `struct si5351_platform_data` via `si5351_dt_parse()`, validates parent clocks, initializes regmap, masks interrupts, and forces XTAL as PLL source on A/B variants.
- Probe then applies DT-requested routing and electrical settings in order: `_si5351_pll_reparent()`, `_si5351_msynth_reparent()`, `_si5351_clkout_reparent()`, `_si5351_clkout_set_drive_strength()`, and `_si5351_clkout_set_disable_state()`.
- It registers the XTAL input gate, optional CLKIN input gate for variant C, the two PLL clocks (with variant B mapping the second slot to the currently unsupported VXCO clock), then per-output multisynth clocks and clkout clocks.
- DT can mark a multisynth as `pll-master`, which causes its `clk_hw` to carry `CLK_SET_RATE_PARENT` so multisynth rate selection can push PLL rates upward.
- PLL rate selection happens in `si5351_pll_determine_rate()`, which clamps the requested VCO into device limits, approximates the fractional part with `rational_best_approximation()`, and fills `p1/p2/p3`. `si5351_pll_set_rate()` then writes those parameters and optionally resets the PLL.
- Multisynth rate selection in `si5351_msynth_determine_rate()` handles three regimes: fractional multisynth0-5, integer-only multisynth6/7, and the >150 MHz divide-by-4 mode. `si5351_msynth_set_rate()` writes parameters and integer/div-by-4 bits.
- Output rate control is separate: `si5351_clkout_determine_rate()` chooses an `rdiv` post-divider, possibly requesting a higher parent rate if the output owns its parent; `si5351_clkout_set_rate()` commits the divider bits.
- Output prepare/unprepare toggles output enable and powerdown bits and can trigger `_si5351_clkout_reset_pll()` for deterministic phase relationships when requested by platform data.

## Dependencies
- Linux common clock framework for hierarchical rate propagation and provider registration.
- I2C plus regmap with custom writable/volatile register filtering.
- Device tree or platform data to define PLL sources, reset policies, per-output parents, drive strength, disable state, and initial target rates.
- Rational approximation helpers for fractional divider synthesis.

## Integration points
- DT compatibles are `silabs,si5351a`, `silabs,si5351a-msop`, `silabs,si5351b`, and `silabs,si5351c`.
- Parent clocks are looked up as `xtal` and `clkin`; variant C can mux either one into each PLL.
- `si53351_of_clk_get()` exports each clkout by numeric index through the OF provider.
- Platform data influences whether PLLs are reset on rate changes and whether clkouts trigger parent PLL resets on enable.

## Risks
- Variant handling is asymmetric: the variant B VXCO path is stubbed and warns that VXCO is unsupported, so boards relying on true VCXO behavior will not get full functionality.
- The driver mixes cached parameter state with live register reads; if out-of-band firmware changes hardware registers after probe, recalculated rates may depend on stale cached values until a fresh read path is triggered.
- Rate programming assumes strict device-specific legal ranges and special cases for multisynth6/7 and divide-by-4 mode; mistakes in parent ownership or DT routing can silently force nearby rates rather than exact matches.
- Output PLL resets are used for phase determinism, but they can disturb sibling clocks sharing the same PLL.

## Test/build signals
- Entry is `module_i2c_driver(si5351_driver)` with `MODULE_DEVICE_TABLE()` for both I2C and OF matching.
- Build-time structure is strong: probe registers every exported clock through `devm_clk_hw_register()` and then publishes a clock provider, so compilation and provider registration are the main integration signals.
- Runtime validation is largely by successful parent lookup, absence of DT parse errors, and successful `clk_set_rate()` for requested initial outputs.
- No dedicated selftests exist in the file; debug output and error logs around parent/rate programming are the primary diagnostics.
