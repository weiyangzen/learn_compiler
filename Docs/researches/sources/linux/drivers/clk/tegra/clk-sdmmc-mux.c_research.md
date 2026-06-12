# Research: sources/linux/drivers/clk/tegra/clk-sdmmc-mux.c

## Purpose
Implements a Tegra-specific SDMMC clock node that combines parent selection, fractional divider programming, and peripheral gate control behind a single common-clock-framework clock. The file exists because SDMMC hardware uses different mux encodings depending on whether the divider is in low-jitter mode (`div == 0`) or non-low-jitter mode (`div != 0`).

## Important APIs/Data Structures
- `struct tegra_sdmmc_mux`: private clock object accessed via `to_clk_sdmmc_mux(hw)`. It carries the MMIO register, divider flags, optional lock, embedded peripheral gate metadata, and delegated gate ops.
- `mux_sdmmc_parents[]`: fixed parent list: `pll_p`, `pll_c4_out2`, `pll_c4_out0`, `pll_c4_out1`, `clk_m`.
- `mux_lj_idx[]` and `mux_non_lj_idx[]`: lookup tables translating logical parent index to hardware selector values for low-jitter vs non-low-jitter paths.
- `tegra_clk_sdmmc_mux_ops`: CCF ops implementing parent queries, rate calculation, rate programming, gating, and context restore.
- `tegra_clk_register_sdmmc_mux_div(...)`: exported constructor that allocates the object, binds periph-gate state, and registers the clock.

## Control Flow
- `tegra_clk_register_sdmmc_mux_div()` initializes `clk_init_data`, resolves the peripheral register bank with `get_reg_bank(clk_num)`, fills `struct tegra_sdmmc_mux`, and registers the composite clock.
- `clk_sdmmc_mux_get_parent()` reads the source register, chooses the proper selector map based on whether the divider field is zero, and translates hardware selector to logical parent index.
- `clk_sdmmc_mux_set_parent()` rewrites only the mux bits, again using the low-jitter or non-low-jitter selector table based on the current divider field.
- `clk_sdmmc_mux_recalc_rate()` computes output rate as `parent_rate * 2 / (div + 2)` with ceiling-style integer handling.
- `clk_sdmmc_mux_determine_rate()` clamps the requested rate to min/max, computes a divider using `div_frac_get()`, and returns the rounded result according to `TEGRA_DIVIDER_ROUND_UP`.
- `clk_sdmmc_mux_set_rate()` computes the divider, optionally takes the spinlock, rewrites both source and divider fields in one register write, then waits with `fence_udelay(2, reg)`.
- Gate-related ops (`is_enabled`, `enable`, `disable`, `disable_unused`) delegate to `tegra_clk_periph_gate_ops` after rebinding the embedded gate `clk_hw` to the composite clock.
- `clk_sdmmc_mux_restore_context()` replays parent and rate using current logical state, which is important after suspend/resume.

## Dependencies
- Linux CCF interfaces from `linux/clk-provider.h`.
- Tegra clock internals from `clk.h`, including `div_frac_get()`, `fence_udelay()`, `periph_clk_enb_refcnt`, `get_reg_bank()`, and `tegra_clk_periph_gate_ops`.
- MMIO accessors `readl_relaxed()`/`writel()`.
- Optional synchronization through a caller-supplied `spinlock_t`.

## Integration Points
- Used by Tegra clock init code that needs an SDMMC source clock with Tegra-specific selector encoding instead of a generic mux/divider.
- Integrates with the peripheral gate subsystem by embedding `struct tegra_clk_periph_gate` state and reusing the generic Tegra peripheral gate ops.
- Assumes parent clocks named in `mux_sdmmc_parents[]` have already been registered elsewhere in the Tegra CAR setup.

## Risks
- Parent encoding depends on current divider state, so code that changes mux and divider out of sequence elsewhere could desynchronize logical vs hardware parent interpretation.
- `clk_sdmmc_mux_set_parent()` trusts the incoming logical index; invalid indices would index the selector tables without a local bounds check.
- `clk_sdmmc_mux_get_parent()` warns and falls back to parent 0 on unknown selector values, which can mask hardware/register corruption.
- Gate delegation relies on correctly binding `gate_hw` to the composite clock before enable/is_enabled calls; misuse would break CCF relationships.

## Test/Build Signals
- No self-tests or assertions beyond `WARN()` on unknown selectors and failed parent lookup during restore.
- Build-time signal is successful linkage against Tegra clock helpers and presence of `struct tegra_sdmmc_mux` definitions in shared headers.
- Runtime validation comes from successful SDMMC clock reparent/rate changes and suspend/resume context restoration without selector mismatch warnings.
