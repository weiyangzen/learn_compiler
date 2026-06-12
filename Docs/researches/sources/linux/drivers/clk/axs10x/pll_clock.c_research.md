# Research: sources/linux/drivers/clk/axs10x/pll_clock.c

## Purpose
This file implements the generic AXS10X PLL clock driver used for ARC and PGU PLL instances. It supports both an early OF-declared ARC variant and a platform-driven PGU variant, with rate selection based on predefined legal divider tuples.

## Important APIs/data structures
- Divider field macros such as `PLL_REG_GET_*` and `PLL_REG_SET_*`, plus `axs10x_encode_div()` for converting integer divisors into hardware bitfields.
- `struct axs10x_pll_cfg`: describes one supported `(rate, idiv, fbdiv, odiv)` combination.
- Static rate tables `arc_pll_cfg[]` and `pgu_pll_cfg[]`.
- `struct axs10x_pll_clk`: owns the MMIO base, lock-status register, chosen rate table, and `clk_hw`.
- Clock ops `axs10x_pll_recalc_rate()`, `axs10x_pll_determine_rate()`, and `axs10x_pll_set_rate()`.

## Control flow
The common runtime path maps divider and lock resources, resolves the parent, selects the table from OF match data, registers the `clk_hw`, and publishes a provider. `determine_rate()` picks the nearest supported table rate to the request, while `set_rate()` encodes and writes the divisors, waits briefly for relock, then checks the lock and error bits before reporting success. `recalc_rate()` reads back the current divisors and reconstructs the resulting frequency. Separately, `of_axs10x_pll_clk_setup()` provides an early `CLK_OF_DECLARE()` path for the ARC PLL, using the `arc_pll_cfg[]` table directly.

## Dependencies
- Common clock framework and platform-driver APIs.
- MMIO access, OF clock-parent lookup, and `of_iomap()` for the early path.
- DT compatibles `snps,axs10x-arc-pll-clock` and `snps,axs10x-pgu-pll-clock`.

## Integration points
- Serves as the generic PLL building block for AXS10X boards needing early ARC clocks or later-probed PGU clocks.
- Shares one set of clock ops across both initialization styles, so hardware semantics are centralized in this file.
- Exposes only predefined legal rates rather than a free-form divider search.

## Risks
- The lock check is time-bounded and can return `-ETIMEDOUT` if hardware responds more slowly than expected.
- Divider encoding is nontrivial; a bug in `axs10x_encode_div()` would corrupt every programmed rate.
- The early ARC path uses manual allocation and unmap cleanup, while the PGU path uses devm, so the two code paths must be maintained consistently.

## Test/build signals
- Build signal: both the `CLK_OF_DECLARE()` path and the platform-driver path must compile and link against the same common ops.
- Probe signal: the PGU driver should reject missing match data or absent MMIO resources.
- Functional signal: requested rates should snap to table-supported outputs, and hardware lock/error bits should confirm a successful rate transition.
