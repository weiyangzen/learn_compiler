# Research: sources/linux/drivers/clk/analogbits/wrpll-cln28hpc.c

## Purpose
Provides a reusable software library for computing configuration values and output rates for the Analog Bits CLN28HPC wide-range PLL. It is not a hardware driver by itself; instead it encapsulates PLL math for integrating IP blocks.

## Important APIs/Data Structures
- Internal helpers: `__wrpll_calc_filter_range()`, `__wrpll_calc_fbdiv()`, `__wrpll_calc_divq()`, `__wrpll_update_parent_rate()`.
- Exported APIs:
  - `wrpll_configure_for_rate(struct wrpll_cfg *c, u32 target_rate, unsigned long parent_rate)`
  - `wrpll_calc_output_rate(const struct wrpll_cfg *c, unsigned long parent_rate)`
  - `wrpll_calc_max_lock_us(const struct wrpll_cfg *c)`
- Key constants: min/max input frequency, post-divider frequency limits, VCO limits, max divisors, `MAX_LOCK_US`, `ROUND_SHIFT`.
- Core state structure is `struct wrpll_cfg`, defined in the public header under `include/linux/clk/analogbits-wrpll-cln28hpc.h`.

## Control Flow
`wrpll_configure_for_rate()` validates and caches parent-rate-derived bounds, handles the bypass case where the target equals the parent, computes an appropriate post-divider `DIVQ`, then iterates possible reference dividers `R` to minimize VCO error while staying within valid frequency ranges. It stores the best `DIVR`, `DIVF`, and loop-filter `range` back into the config. `wrpll_calc_output_rate()` performs the inverse calculation from a populated config, while `wrpll_calc_max_lock_us()` returns a fixed lock-time budget.

## Dependencies
- Kernel math helpers: `div_u64`, `div64_u64`, `ilog2`, `abs`, `DIV_ROUND_UP_ULL`, `do_div`.
- Public WRPLL API header.
- Module export and metadata infrastructure.

## Integration Points
- Intended to be called by SoC-specific clock drivers that own the actual register layout and programming sequence.
- Exported GPL symbols let external drivers compute rates, locking delays, and encoded divider values without reimplementing PLL math.
- The algorithm assumes caller-managed synchronization and caller-managed hardware reprogramming around glitch-prone PLL updates.

## Risks
- External feedback mode is explicitly unsupported in `wrpll_calc_output_rate()` and returns `ULONG_MAX` after warning.
- `wrpll_configure_for_rate()` returns `-1` on `DIVQ` failure instead of a standard errno, which is inconsistent with the rest of the API.
- The search minimizes error but does not encode policy about preferred operating points beyond datasheet constraints.

## Test/Build Signals
- Build signal is successful export of the GPL symbols and compilation against the public WRPLL header.
- Runtime validation comes from downstream drivers comparing requested and computed rates and respecting `wrpll_calc_max_lock_us()` during reprogramming.
