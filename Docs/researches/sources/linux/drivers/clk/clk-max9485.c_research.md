# Research: sources/linux/drivers/clk/clk-max9485.c

## Purpose
Implements the Maxim MAX9485 programmable audio clock generator as an I2C-backed clock provider. It models one configurable base clock output plus three enable-only child outputs derived from the same single-byte hardware register.

## Important APIs/data structures
- `struct max9485_rate`: table entry mapping an output rate to the device register encoding.
- `struct max9485_driver_data`: device-global state containing parent `xclk`, cached register value, regulator, optional reset GPIO, and four child `clk_hw` objects.
- `struct max9485_clk_hw`: per-clock runtime state with enable bit and back-pointer.
- Static topology table `max9485_clks[]` defines each clock's ops and parent relationship.

## Control flow
- `max9485_i2c_probe()` allocates driver state, acquires the input clock, enables the `vdd` regulator, acquires optional reset GPIO, reads the current device register over I2C, then registers four clocks.
- `max9485_update_bits()` is the shared mutation path:
  update cached `reg_value`, send the new byte over I2C, and return success/error.
- `max9485_clkout_set_rate()` looks up an exact supported rate in `max9485_rates[]` and programs the frequency bits.
- `max9485_clkout_determine_rate()` rounds arbitrary requests to the nearest supported table entry.
- `max9485_clkout_recalc_rate()` reverse-maps the cached frequency bits back to a rate.
- `mclkout`, `clkout1`, and `clkout2` only implement prepare/unprepare by setting their enable bits; `clkout1` and `clkout2` inherit rate from the programmable `clkout`.
- Suspend/resume simply assert/deassert reset GPIO and rewrite the cached register on resume.
- Probe ends by exporting an OF provider that indexes directly into the `hw[]` array.

## Dependencies
- I2C subsystem.
- Common clock framework.
- Regulator and GPIO consumer APIs.
- DT clock-output naming and OF provider support.

## Integration points
- Depends on an external parent input clock named `"xclk"`.
- Child clock hierarchy is internal:
  `clkout1` and `clkout2` are registered with `CLK_SET_RATE_PARENT` so rate requests propagate to `clkout`.
- Power management relies on the cached single-byte register image to restore device state after resume.

## Risks
- `max9485_of_clk_get()` does not bounds-check the requested index, so malformed DT clock specifiers can access outside the intended clock array.
- Probe enables the regulator but does not register a matching disable path here; lifetime management is delegated to devm plus device lifecycle.
- Supported rates are hard-coded and exact; unsupported rates are rounded or rejected rather than synthesized.
- Driver state assumes the single register always reflects all clock state, so any undocumented hardware bits would be overwritten.

## Test/build signals
- Module I2C driver with OF and I2C ID tables and system-sleep PM hooks.
- No local tests; the rate table and cached-register design make behavior relatively easy to reason about.
