# Research: sources/linux/drivers/clk/socfpga/clk-pll-s10.c

## Purpose
This file provides shared PLL constructors and rate formulas for Stratix10, Agilex, N5X, and Agilex5 clock-manager drivers. It is the modern SoCFPGA PLL helper layer for 64-bit platforms.

## Important APIs/Data Structures
- Family-specific rate calculators `n5x_clk_pll_recalc_rate()`, `agilex_clk_pll_recalc_rate()`, `clk_pll_recalc_rate()`, and `clk_boot_clk_recalc_rate()` encode the different PLL register layouts.
- Parent selectors `clk_pll_get_parent()` and `clk_boot_get_parent()` expose source mux state.
- `clk_pll_prepare()` and `n5x_clk_pll_prepare()` bring PLLs out of reset before use.
- Constructor functions `s10_register_pll()`, `agilex_register_pll()`, `n5x_register_pll()`, and `agilex5_register_pll()` map descriptor structs to registered `clk_hw` objects.

## Control Flow
Top-level platform drivers call one of the constructor helpers for each descriptor. Each helper allocates a `struct socfpga_pll`, binds the register address relative to the clock-manager base, chooses an ops table based on both family and whether the clock name is `"boot_clk"`, fills parent metadata from either `clk_parent_data` or raw parent-name arrays, and registers the clock.

At runtime, `prepare` deasserts reset in the relevant control register, `get_parent` reports the selected reference source, and `recalc_rate` reads the hardware-specific divider/multiplier fields to reconstruct output rate. The implementation intentionally keeps all programming logic in helper constructors rather than in top-level platform drivers.

## Dependencies
- Shared SoCFPGA descriptor definitions from `stratix10-clk.h` and `clk.h`.
- Linux CCF, MMIO, and allocation helpers.

## Integration Points
- Consumed by `clk-agilex.c`, `clk-agilex5.c`, and the Stratix10 top-level clock-manager driver.
- Provides the foundational PLL parents used by all later periph and gate registrations on those platforms.

## Risks
- Multiple families share one file but use different register layouts and reset locations, so family selection must stay exact.
- Boot-clock handling is name-based; a descriptor rename would select the wrong ops table.
- The constructors allocate per-clock state but leave failure handling to callers, which often continue after an error.

## Test/Build Signals
- Constructor callers print failures with the descriptor name.
- Runtime validation comes from sensible PLL rates and successful deassertion of reset-dependent clocks during platform bring-up.
