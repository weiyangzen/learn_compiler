# Research: sources/linux/drivers/clk/tegra/clk-tegra-super-cclk.c

## Purpose
Implements a CPU-clock-specific wrapper around the generic Tegra super-clock logic. It adds CPU policy for choosing PLLP vs PLLX, handles thermal slowdown semantics, and provides pre/post hooks for safely reparenting CPU clocks away from PLLX during PLLX rate changes.

## Important APIs/Data Structures
- File-global `cclk_super`: singleton pointer to the registered CPU super clock object.
- File-global `cclk_on_pllx`: remembers whether the CPU clock was running from PLLX across a temporary PLLX rate change.
- `tegra_cclk_super_ops` and `tegra_cclk_super_mux_ops`: CPU-specific CCF ops layered on top of `tegra_clk_super_ops`.
- `tegra_clk_register_super_cclk(...)`: singleton constructor for the CPU super clock.
- `tegra_cclk_pre_pllx_rate_change()` / `tegra_cclk_post_pllx_rate_change()`: coordination hooks around PLLX retuning.

## Control Flow
- Simple get/set-rate parent operations delegate to generic `tegra_clk_super_ops`.
- `cclk_super_recalc_rate()` checks `TSENSOR_SLOWDOWN`; if thermal throttling is active, the effective CPU rate is divided by two. If the parent is PLLX, the returned rate is just `parent_rate >> div2`; otherwise it uses the generic super-clock divider path and then applies the thermal divide-by-two.
- `cclk_super_determine_rate()` chooses the best parent:
  - If requested rate is less than or equal to PLLP’s rate, it prefers PLLP to save power by allowing PLLX to turn off.
  - On Tegra20 it forces the rate to full PLLP rate.
  - On later variants it runs generic super-clock rounding with PLLP as the chosen parent.
  - If the requested rate exceeds PLLP, it rounds directly against PLLX and chooses PLLX.
- `tegra_clk_register_super_cclk()` allocates the singleton, selects mux-only ops for `TEGRA20_SUPER_CLK` or full divider ops otherwise, disables the skipper/div2 path in `reg + 4` via `SUPER_CDIV_ENB`, and registers the clock.
- `tegra_cclk_pre_pllx_rate_change()` records whether CPU is currently on PLLX and temporarily reparents to PLLP if so.
- `tegra_cclk_post_pllx_rate_change()` restores PLLX parentage if it was previously in use.

## Dependencies
- Generic super-clock machinery from `clk-super.c` and definitions in `clk.h`.
- Linux CCF utilities, MMIO accessors, and allocator helpers.
- Hardware parent ordering assumptions: `PLLP_INDEX` is 4 and `PLLX_INDEX` is 8 in this wrapper’s parent tables.

## Integration Points
- Intended for SoC CPU clock trees where CPU can run from PLLP or PLLX and where safe PLLX retuning requires temporary reparenting.
- Exposes helper hooks likely called by PLLX or cpufreq/DFLL-related control paths during dynamic CPU-frequency transitions.
- Stores a singleton because only one CPU super clock instance is expected in the system.

## Risks
- Singleton enforcement means a second registration attempt returns `-EBUSY`.
- Parent-index constants are hard-coded; mismatched caller parent lists would break rate selection and reparent safety.
- Thermal slowdown handling only affects rate reporting, not parent/divider programming, so consumers must understand that actual hardware rate can differ from nominal programmed settings when `TSENSOR_SLOWDOWN` is set.
- `WARN_ON_ONCE()` is used if required parent indices are missing, and rate calculation then fails.

## Test/Build Signals
- Runtime correctness is visible in CPU frequency transitions, especially when changing PLLX rate without locking up the CPU cluster.
- Thermal throttling should be reflected in recalculated CPU clock rate.
- Build success requires the generic super-clock support and Tegra clock internal helpers.
