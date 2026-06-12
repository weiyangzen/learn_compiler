# Research: sources/linux/drivers/clk/tegra/clk-pll-out.c

## Purpose
Implements gated PLL output clocks on Tegra, where a child output is controlled by enable and reset bits in a shared register.

## Important APIs/data structures
- `struct tegra_clk_pll_out` from the shared Tegra clock headers.
- `clk_pll_out_is_enabled()`: checks enable and reset bits.
- `clk_pll_out_enable()/disable()`: update those bits with required delays.
- `tegra_clk_pll_out_restore_context()`: reapplies state based on enable count.
- `tegra_clk_register_pll_out()`: exported constructor.

## Control flow
Registration allocates the PLL-output structure, fills register pointer, bit positions, flags, and optional lock, and registers the clock with `tegra_clk_pll_out_ops`. Runtime enable/disable paths lock if needed, update both enable and reset bits together, write the register, and wait 2 microseconds. Context restore mirrors the desired logical enable state inferred from `__clk_get_enable_count()`.

## Dependencies
- CCF core APIs.
- Shared Tegra clock definitions from `clk.h`.
- MMIO access and optional spinlock protection.

## Integration points
- Used by Tegra PLL registration code to expose individual post-PLL outputs as CCF clocks.
- Parent name is supplied by caller and may be absent for root-like registrations.

## Risks
- State is inferred from paired enable/reset bits; hardware behavior outside that simple model would not be captured.
- Restore logic depends on CCF enable counts rather than saved hardware state.

## Test/build signals
- Built in the common Tegra clock core.
- Runtime validation is straightforward: output clocks should gate cleanly and restore correctly after context loss.
