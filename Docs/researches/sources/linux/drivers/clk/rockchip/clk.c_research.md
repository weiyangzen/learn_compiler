# Research: sources/linux/drivers/clk/rockchip/clk.c

## Purpose
This file is the generic Rockchip common-clock implementation layer. It turns `rockchip_clk_branch` and `rockchip_pll_clock` descriptors into registered Linux clocks, manages provider state, supports fractional and factor clocks, handles late linked-gate registration, and installs restart handling.

## Important APIs/data structures
- `rockchip_clk_register_branch()`: builds mux/divider/gate composite clocks from descriptor fields.
- `struct rockchip_clk_frac`: state bundle for fractional divider clocks with an optional child mux and rate-change notifier.
- `rockchip_clk_register_frac_branch()`: registers fractional composite clocks and optional child muxes.
- `rockchip_clk_register_factor_branch()`: registers fixed-factor clocks, optionally wrapped with a gate.
- `struct rockchip_clk_provider`: allocated by `rockchip_clk_init_base()` and stores register base, lookup table, GRF handles, and spinlock.
- Provider-facing APIs: `rockchip_clk_init()`, `rockchip_clk_init_early()`, `rockchip_clk_finalize()`, `rockchip_clk_of_add_provider()`.
- Registration APIs: `rockchip_clk_register_plls()`, `rockchip_clk_register_branches()`, `rockchip_clk_register_late_branches()`, `rockchip_clk_register_armclk()`, `rockchip_clk_register_armclk_multi_pll()`.
- Utility APIs: `rockchip_clk_find_max_clk_id()`, `rockchip_clk_protect_critical()`, `rockchip_register_restart_notifier()`.

## Control flow
- SoC code allocates a provider with `rockchip_clk_init()` or `rockchip_clk_init_early()`, which creates a `clk_onecell_data` table and resolves the system GRF regmap.
- `rockchip_clk_register_plls()` walks a PLL descriptor array and registers each PLL through `rockchip_clk_register_pll()`.
- `rockchip_clk_register_branches()` iterates the `rockchip_clk_branch` array, switches on `branch_type`, and dispatches to the correct helper for mux, divider, gate, composite, MMC, inverter, factor, DDR, or fractional branches.
- Fractional branches may register an extra mux child and attach a notifier so rate changes temporarily remux to the fractional parent, then restore the old source on `POST_RATE_CHANGE`.
- `rockchip_clk_register_late_branches()` separately creates platform devices for `branch_linked_gate` entries, deferring runtime-PM-aware linked gates to `gate-link.c`.
- `rockchip_register_restart_notifier()` stores restart register state globally and installs a restart handler that optionally runs a callback and then writes `0xfdb9` to the selected reset register.

## Dependencies
- Linux common clock framework, platform device support, notifier and restart-handler infrastructure, syscon/regmap, and spinlocks.
- Rockchip-specific helpers declared in `clk.h` and lower-level clock implementations such as PLL, MMC, DDR, inverter, and CPU clock helpers from sibling files.

## Integration points
- This file is the central backend used by SoC-specific files such as `clk-rv1126b.c`.
- `gate-link.c` depends on `rockchip_clk_register_late_branches()` creating `rockchip-gate-link-clk` platform devices.
- `softrst.c` is separate, but SoC init files typically call both the clock-registration APIs here and reset registration APIs from `clk.h`.
- Consumers resolve clocks through the onecell provider installed by `rockchip_clk_of_add_provider()`.

## Risks
- Registration is data-driven; mismatched `branch_type` fields or offsets fail at runtime with limited structural checking.
- The restart handler stores state in file-global variables, so the design assumes one effective Rockchip restart target per system.
- Fractional notifier logic is subtle and depends on parent topology being described correctly in the child mux metadata.
- `rockchip_clk_protect_critical()` enables clocks without explicit error handling, so bad lookups could hide issues until runtime.

## Test/build signals
- Build success requires the surrounding Rockchip clock helper symbols to match the prototypes used here.
- Runtime signals include successful provider registration, expected parent/rate behavior, correct late linked-gate instantiation, and working reboot handling.
- Error paths emit `pr_err()`/`dev_err()` logs when branch registration, PLL registration, or restart-handler installation fails.
