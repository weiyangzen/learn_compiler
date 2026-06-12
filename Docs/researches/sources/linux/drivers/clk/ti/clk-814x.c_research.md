# Research: sources/linux/drivers/clk/ti/clk-814x.c

## Purpose
This file provides DM814x-specific clock initialization data and boot-time sequencing for TI81xx platforms. It mostly acts as SoC glue: it exposes `dm814_clkctrl_data`, a small `ti_dt_clk` alias table, and initcalls that bring ADPLL-related devices online after timer clocks have been initialized.

## Important APIs/data structures
- `dm814_default_clkctrl_regs[]`, `dm814_alwon_clkctrl_regs[]`, `dm814_alwon_ethernet_clkctrl_regs[]`: static `omap_clkctrl_reg_data` tables that map module offsets to parents and flags such as `CLKF_SW_SUP` and `CLKF_NO_IDLEST`.
- `dm814_clkctrl_data[]`: top-level address-to-register-table map consumed by `clkctrl.c`.
- `dm814_clks[]`: alias list passed to `ti_dt_clocks_register()` for non-standard names like `timer_sys_ck`.
- `timer_clocks_initialized`: boot-order guard shared by both initcalls.
- `dm814x_adpll_early_init()`: `core_initcall` that finds the `pllss` node and calls `of_platform_populate()` once timer clocks exist.
- `dm814x_adpll_enable_init_clocks()`: `postcore_initcall` that gets and enables required ADPLL outputs.
- `dm814x_dt_clk_init()`: SoC entry point that registers aliases, disables autoidle globally, adds generic aliases, and marks timer clocks ready.

## Control flow
Boot starts in `dm814x_dt_clk_init()`, which registers DT aliases and disables autoidle for all OMAP clocks. It then calls `ti_clk_add_aliases()` and a no-op `omap2_clk_enable_init_clocks(NULL, 0)`, finally setting `timer_clocks_initialized = true`.

Later, `dm814x_adpll_early_init()` runs as a `core_initcall`. If timer clocks are ready, it resolves the `pllss` node and populates child platform devices, delegating deeper PLL handling to other drivers.

Finally, `dm814x_adpll_enable_init_clocks()` runs as a `postcore_initcall`, looks up named clocks such as `pll040clkout` and `pll290clkout`, and enables them so MPU and DDR PLL outputs are available early.

## Dependencies
- TI common clock helpers from `clock.h`, especially `ti_dt_clocks_register()`, `ti_clk_add_aliases()`, and `omap2_clk_disable_autoidle_all()`.
- `clkctrl.c`, which consumes `dm814_clkctrl_data`.
- Device tree bindings from `dt-bindings/clock/dm814.h`.
- OF platform population via `of_platform_populate()` for the `pllss` subtree.

## Integration points
- `clkctrl.c` selects `dm814_clkctrl_data` when the machine is compatible with `ti,dm814`.
- Other TI clock code relies on the alias names established in `dm814_clks[]`.
- The ADPLL platform devices created under `pllss` are expected to bind to separate drivers later in boot.

## Risks
- Boot ordering is implicit. Both initcalls silently abort if `timer_clocks_initialized` is false, so refactoring call order can break ADPLL bring-up.
- The `pllss` node name is hard-coded; DT renames would break early population.
- Clock enable failures only warn and continue, which can leave DDR/MPU related clocks partially configured.

## Test/build signals
- Build signal: inclusion of `dt-bindings/clock/dm814.h` and use of `dm814_clkctrl_data` show it is compiled as part of TI81xx clock support.
- Runtime signal: successful boot should show no warnings from `clk_get()` / `clk_prepare_enable()` for `pll040clkout` and `pll290clkout`.
- Runtime signal: `pllss` child devices should be populated after `core_initcall`.
