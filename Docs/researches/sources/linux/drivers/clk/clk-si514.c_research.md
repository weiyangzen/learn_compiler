# Research: sources/linux/drivers/clk/clk-si514.c

## Purpose
This driver controls the Silicon Labs Si514 programmable oscillator as a single output clock whose frequency can be recalculated and reprogrammed at runtime. It models output enable state, reads back multiplier/divider settings from the chip, and computes valid new settings within the device's VCO and output-frequency limits.

## Important APIs/Data Structures
`struct clk_si514` stores the `clk_hw`, I2C client, and regmap. `struct clk_si514_muldiv` captures the chip's multiplier and divider representation: a 29-bit fractional multiplier, integer multiplier, and two-stage divider. Core helpers are `si514_get_muldiv()`, `si514_set_muldiv()`, `si514_calc_muldiv()`, and `si514_calc_rate()`, with clock operations layered on top.

## Control Flow
`si514_probe()` allocates state, initializes the regmap, sets the clock name from DT or node name, registers the clock hardware, and publishes a simple OF provider. At runtime, `recalc_rate()` reads current registers and converts them to a frequency, `determine_rate()` computes the nearest achievable settings for a requested rate, and `set_rate()` disables output, programs the new settings, triggers calibration, waits up to roughly 10 ms, and re-enables output if it had been enabled previously.

## Dependencies
The file depends on I2C, regmap, the common clock framework, and chip-specific timing behavior such as calibration delay. It assumes the Si514's internal reference frequency and divider constraints defined in the source remain constant.

## Integration Points
Integration is through I2C or OF matching on `silabs,si514`, with a simple OF clock provider for downstream consumers. Other drivers interact only through standard `clk_*` APIs; all oscillator-specific programming stays local to this file.

## Risks
Large rate changes are implemented by fully disabling the output and recalibrating, which is safe but causes output interruption. The driver does not implement the Si514's finer "on the fly" small-ppm adjustment path, so some potential hardware capability is unused. If `si514_set_muldiv()` fails partway through programming, the comments correctly note that hardware may be left in an undefined state.

## Test/Build Signals
Build integration is through `module_i2c_driver()` with both I2C and OF ID tables. Runtime evidence of health is successful regmap creation, provider registration, and stable recalculated rates after programming. The file contains no explicit tests, so hardware verification is needed for rate accuracy and glitch behavior.
