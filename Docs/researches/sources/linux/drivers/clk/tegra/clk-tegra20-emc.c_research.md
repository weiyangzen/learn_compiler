# Research: sources/linux/drivers/clk/tegra/clk-tegra20-emc.c

## Purpose
Implements the Tegra20 EMC clock as a critical mux/divider clock with Tegra20-specific extras: optional low-jitter selection of `pll_m_ud`, a callback-driven rate-rounding policy owned by the EMC driver, and a software-controlled `MC_EMC_SAME_FREQ` bit.

## Important APIs/Data Structures
- `struct tegra_clk_emc`: holds the EMC clock hardware node, MMIO register, `mc_same_freq`, `want_low_jitter`, and the EMC driver’s rounding callback plus callback argument.
- Parent set `emc_parent_clk_names[] = { "pll_m", "pll_c", "pll_p", "clk_m" }`.
- CCF ops in `tegra_clk_emc_ops`: `recalc_rate`, `get_parent`, `set_parent`, `set_rate`, `set_rate_and_parent`, `determine_rate`.
- Exported helpers:
  - `tegra20_clk_set_emc_round_callback(...)`
  - `tegra20_clk_emc_driver_available(...)`
  - `tegra20_clk_register_emc(...)`
  - `tegra20_clk_prepare_emc_mc_same_freq(...)`

## Control Flow
- `tegra20_clk_register_emc()` allocates the object, marks the `emc` clock as `CLK_IS_CRITICAL`, sets the four parents, stores the MMIO register and low-jitter preference, and registers the clock.
- `emc_recalc_rate()` reads the divisor field and computes `DIV_ROUND_UP(parent_rate * 2, div + 2)`.
- `emc_set_parent()`, `emc_set_rate()`, and `emc_set_rate_and_parent()` all rewrite the CAR register while also managing two Tegra20-specific policy bits:
  - `USE_PLLM_UD` if parent is `pll_m`, divider is zero, and `want_low_jitter` is true
  - `MC_EMC_SAME_FREQ` when `mc_same_freq` has been prepared by software
- `emc_determine_rate()` first asks the external callback to round the request into an acceptable EMC rate. It then searches each parent clock for one whose rate can realize that EMC rate exactly with the hardware divider.
- `tegra20_clk_set_emc_round_callback()` looks up the registered `emc` clock by name and stores the callback pointer and opaque argument into the private object.
- `tegra20_clk_prepare_emc_mc_same_freq()` similarly looks up the EMC object and toggles the `mc_same_freq` software flag for the next programming operation.

## Dependencies
- Linux CCF, MMIO helpers, and slab allocation.
- Tegra shared clock helpers from `clk.h`, especially `div_frac_get()` and `fence_udelay()`.
- External EMC policy provider through the `tegra20_clk_emc_round_cb` callback type.

## Integration Points
- Registered by Tegra20 SoC clock init code as the `emc` clock.
- Exposes an explicit readiness check `tegra20_clk_emc_driver_available()` so other code can determine whether the external rounding policy has been installed.
- Coordinates with memory-controller logic via `MC_EMC_SAME_FREQ` and callback-selected rates.

## Risks
- The clock cannot choose rates on its own; without a registered rounding callback, `emc_determine_rate()` would dereference a null callback path if invoked.
- Exact-rate matching is strict: if no parent/divider pair produces the callback-chosen rate, the operation fails with `-EINVAL`.
- Low-jitter behavior is limited to the exact `pll_m` plus zero-divider case and depends on `want_low_jitter` being set at registration time.

## Test/Build Signals
- Runtime diagnostics include a one-time error if no parent can realize the requested EMC rate.
- Successful system memory-clock transitions on Tegra20 depend on the external EMC code installing the rounding callback.
- Build signal is successful compilation against the Tegra clock callback types and helper functions.
