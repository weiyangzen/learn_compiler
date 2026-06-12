# Research: sources/linux/drivers/clk/qcom/clk-spmi-pmic-div.c

## Purpose
This file provides a simple clock-divider driver for Qualcomm PMIC clock dividers exposed through an SPMI parent regmap. It models a bank of divider outputs backed by PMIC registers and handles the hardware-specific enable/disable timing delays around divider reconfiguration.

## Important APIs/data structures
- `struct clkdiv`: per-divider object containing the parent regmap, base offset, spinlock, embedded `clk_hw`, and cached CXO period in nanoseconds.
- `struct spmi_pmic_div_clk_cc`: flexible array container for all divider instances published by one device node.
- `div_factor_to_div()` / `div_to_div_factor()`: conversion helpers between encoded PMIC divider factors and effective powers-of-two divisors.
- `is_spmi_pmic_clkdiv_enabled()`: reads `REG_EN_CTL` and tests `REG_EN_MASK`.
- `__spmi_pmic_clkdiv_set_enable_state()`: writes the enable bit and waits the required number of CXO periods after enable or disable.
- `clk_spmi_pmic_div_set_rate()`: safe reprogramming path that disables a running divider before updating the factor bits and optionally re-enables it.
- `spmi_pmic_div_clk_hw_get()`: OF provider callback using 1-based clock indices.

## Control flow
- Probe enters `spmi_pmic_clkdiv_probe()`, reads the base `reg` property and `qcom,num-clkdivs`, gets the parent regmap from the PMIC device, and fetches the `xo` parent clock to derive the CXO period.
- It allocates one `struct clkdiv` per divider, assigning consecutive bases separated by `0x100`, initializes a shared `clk_init_data`, then registers every divider clock.
- After registration, probe installs an OF clock provider whose indices start at 1 rather than 0.
- Runtime enable and disable operations lock the divider spinlock and call `spmi_pmic_clkdiv_set_enable_state()`, which reads the current divider factor and applies the required write plus delay sequence.
- `determine_rate` rounds the requested rate to the nearest supported power-of-two divide from the parent.
- `set_rate` disables the divider if necessary, updates the divisor field in `REG_DIV_CTL1`, and re-enables using the new factor so the settling delay matches the programmed divider.

## Dependencies
- Linux common clock framework, regmap, and platform-device support.
- Parent PMIC regmap supplied by the parent device.
- A parent `xo` clock used only to compute nanosecond delays.
- Device tree properties `reg` and `qcom,num-clkdivs`.

## Integration points
- The driver acts as an OF clock provider for child consumers beneath an SPMI PMIC node.
- It depends on the parent PMIC driver having already exposed a regmap.
- Divider instances are unnamed in DT and are instead generated as `div_clk1`, `div_clk2`, and so on, matching the 1-based provider lookup convention.

## Risks
- Timing correctness depends on `clk_get_rate("xo")`; a wrong parent rate yields wrong nanosecond delays around enable transitions.
- The code assumes consecutive divider register windows spaced by `0x100`; a PMIC layout change would require code updates.
- Indexing is intentionally 1-based in the OF provider, which is easy for consumers or maintainers to misuse.
- Regmap reads in helpers ignore return values, so bus-level read failures could silently look like disabled or factor-zero states.

## Test/build signals
- Build-time signal: the file is a `module_platform_driver` for compatible `qcom,spmi-clkdiv` and depends on regmap and CCF support.
- Runtime signal: probe emits explicit errors when required DT properties, the parent regmap, or the `xo` clock are missing.
- There are no embedded unit tests; useful validation is successful provider registration plus functional rate switching and enable timing on divider consumers.
