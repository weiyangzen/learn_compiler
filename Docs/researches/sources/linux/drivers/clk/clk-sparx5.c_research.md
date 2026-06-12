# Research: sources/linux/drivers/clk/clk-sparx5.c

## Purpose
This driver provides the Microchip Sparx5 DPLL clock block to the Linux common clock framework. It exposes a small fixed set of PLL-backed clocks and supports exact integer and limited fractional rate selection through a simple MMIO register format.

## Important APIs and data structures
- `struct s5_hw_clk` stores a `clk_hw` and the MMIO register backing one Sparx5 clock.
- `struct s5_clk_data` groups the shared base address and the array of exported clocks.
- `struct s5_pll_conf` is the temporary rate-programming model: divider, optional fractional rotation enable, rotation selector, direction, and pre-divider.
- `s5_calc_freq()`, `s5_search_fractional()`, and `s5_calc_params()` implement exact or best-fit rate computation.
- `s5_pll_ops` provide enable, disable, determine-rate, set-rate, and recalc-rate functionality.

## Control flow
- `s5_clk_probe()` allocates driver state, maps the MMIO resource, then iterates over `N_CLOCKS` to register each clock with the same ops and a single unnamed parent source index.
- After registration it publishes a custom OF provider via `s5_clk_hw_get()`, which validates the requested numeric index.
- `s5_pll_determine_rate()` calls `s5_calc_params()` and returns the effective rate, allowing fractional search when integer division is not exact.
- `s5_pll_set_rate()` requires an exact representable result; if `s5_calc_params()` only yields an approximation, it returns `-EOPNOTSUPP`.
- `s5_pll_recalc_rate()` decodes the live register fields and returns zero if the clock is disabled.
- Enable and disable are simple `PLL_CLK_ENA` bit toggles.

## Dependencies
- Linux common clock framework.
- MMIO access and generic bitfield helpers.
- OF clock provider support and DT binding indices from `microchip,sparx5.h`.

## Integration points
- OF compatible is `microchip,sparx5-dpll`.
- Exports a provider with indices matching `N_CLOCKS` from the DT binding header.
- Registered as a built-in platform driver via `builtin_platform_driver()`, which fits early SoC clock-controller initialization.

## Risks
- Fractional support is intentionally narrow: the search space is bounded to one divider and small rotation settings, so many requested frequencies will only be approximated and then rejected by `set_rate`.
- There is no explicit lock around register access; the driver assumes simple direct MMIO updates are sufficient for this block.
- Returning zero rate when disabled is simple but can surprise consumers if disable state is not expected.

## Test/build signals
- Build and integration signal is the built-in platform-driver registration plus successful OF provider creation.
- Runtime validation is largely whether exact requested rates are accepted or rejected cleanly and whether `recalc_rate()` matches programmed register fields.
- The file contains no selftests or probe-time polling logic.
