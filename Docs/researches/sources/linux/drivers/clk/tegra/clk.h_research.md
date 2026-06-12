# Research: sources/linux/drivers/clk/tegra/clk.h

## Purpose
This header is the central contract for the Tegra common clock driver subtree. It defines the register offsets, per-clock data structures, registration helpers, and cross-file APIs used by Tegra CAR, PLL, peripheral, super-clock, SDMMC, and EMC clock implementations.

## Important APIs/Data Structures
- `struct tegra_clk_sync_source`, `struct tegra_clk_frac_div`, `struct tegra_clk_pll`, `struct tegra_clk_periph`, `struct tegra_clk_super_mux`, and `struct tegra_sdmmc_mux` model the major Tegra clock types.
- `struct tegra_clk_pll_params` and `struct tegra_clk_pll_freq_table` carry the hardware description needed by PLL implementations, including limits, register locations, flags, and callback hooks.
- Registration APIs such as `tegra_clk_register_pll*()`, `tegra_clk_register_periph*()`, `tegra_clk_register_super_*()`, `tegra*_clk_register_emc()`, and `tegra_clk_dev_register()` are the public factory surface other Tegra clock source files call.
- Init-time helper structures `struct tegra_periph_init_data`, `struct tegra_clk_init_table`, `struct tegra_clk_duplicate`, `struct tegra_clk`, and `struct tegra_devclk` bridge DT IDs, Linux clock lookup aliases, and board-specific initialization tables.

## Control Flow
There is no runtime logic here beyond the `fence_udelay()` macro and inline EMC stubs under `#ifdef CONFIG_TEGRA124_CLK_EMC`. Control flow is indirect: platform-specific Tegra clock drivers populate these structs, then call the registration helpers declared here to instantiate clock hardware and publish providers.

## Dependencies
- Kernel clock framework headers: `linux/clk-provider.h`, `linux/clkdev.h`.
- Delay helpers from `linux/delay.h`.
- Optional EMC integration through `CONFIG_TEGRA124_CLK_EMC`.

## Integration Points
- Shared by many Tegra clock implementation files under `drivers/clk/tegra/`.
- Connects DT clock IDs to runtime clock arrays through `tegra_lookup_dt_id()` and `tegra_add_of_provider()`.
- Couples Tegra clock drivers to suspend/resume (`tegra_clk_periph_suspend/resume`, `tegra_clk_osc_resume`), CPU clock rate changes (`tegra_cclk_pre_pllx_rate_change`, `tegra_cclk_post_pllx_rate_change`), and EMC subdrivers.

## Risks
- The header is macro-heavy and encodes hardware register layout directly; a wrong field width, register offset, or valid-mask constant can break many clocks at once.
- Several structs expose callback hooks and flag combinations that must stay consistent with the implementation file using them; mismatches will compile but fail at runtime.
- The Tegra210 valid enable masks exist to avoid PSLVERR on undefined bits, so consumers that bypass these masks are risky.

## Test/Build Signals
- No standalone tests live here; confidence comes from successful compilation of the Tegra clock subtree and boot-time clock bring-up.
- The conditional inline EMC stubs show the header is expected to build in configurations both with and without the EMC driver.
- Because this header exports many shared prototypes, build breakage in dependent Tegra source files is the main signal that interface changes are unsafe.
