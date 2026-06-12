# Research: sources/linux/drivers/clk/axs10x/i2s_pll_clock.c

## Purpose
This driver exposes the Synopsys AXS10X I2S PLL as a common-clock provider with a small fixed set of supported output rates. It programs the hardware directly from precomputed register tables selected by parent frequency.

## Important APIs/data structures
- `struct i2s_pll_cfg`: one supported output-rate configuration, containing raw register values for `IDIV`, `FBDIV`, `ODIV0`, and `ODIV1`.
- `i2s_pll_cfg_27m[]` and `i2s_pll_cfg_28m[]`: configuration tables for 27 MHz and 28.224 MHz parents.
- `struct i2s_pll_clk`: driver-private state holding the MMIO base, `clk_hw`, and `device` pointer.
- Clock ops `i2s_pll_recalc_rate()`, `i2s_pll_determine_rate()`, and `i2s_pll_set_rate()`.
- `i2s_pll_clk_probe()`: platform-driver registration entry point.

## Control flow
Probe allocates the private structure, maps the register resource, resolves the single parent clock, registers a `clk_hw`, and publishes a simple DT provider. At runtime, `determine_rate()` first picks the correct configuration table for the parent frequency and then accepts only exact rates listed in that table. `set_rate()` looks up the matching row and writes all four PLL registers in one shot, while `recalc_rate()` reconstructs the current output from the encoded divider values read back from hardware.

## Dependencies
- Common clock framework registration and simple provider helpers.
- Platform-driver MMIO resource mapping.
- DT compatible `snps,axs10x-i2s-pll-clock` and a valid single parent clock.

## Integration points
- Supplies audio-oriented PLL outputs to I2S-related consumers on AXS10X systems.
- Exposes only the finite set of table-backed sample-clock rates encoded in the source.
- Uses DT parent frequency as a contract: the parent must be either 27 MHz or 28.224 MHz.

## Risks
- Unsupported parent frequencies immediately fail rate determination and rate changes.
- Supported output rates are hard-coded, so new board requirements require source changes rather than a flexible divider search.
- The driver assumes the raw register encoding remains stable across AXS10X hardware variants.

## Test/build signals
- Build signal: successful module build confirms the driver still matches common clock and platform-driver APIs.
- Probe signal: the provider should only appear when a valid MMIO resource and parent clock exist.
- Functional signal: requesting a listed audio clock rate should program the corresponding table entry and report the same rate through `recalc_rate()`.
