# Research: sources/linux/drivers/clk/ti/clk-816x.c

## Purpose
This file supplies DM816x-specific clockctrl register descriptions, DT aliases, and a minimal SoC clock init routine. Unlike `clk-814x.c`, it does not stage extra platform population; it mainly feeds the generic TI clock framework with DM816-specific wiring.

## Important APIs/data structures
- `dm816_default_clkctrl_regs[]` and `dm816_alwon_clkctrl_regs[]`: `omap_clkctrl_reg_data` tables describing module parents and software/no-idlest behavior.
- `dm816_clkctrl_data[]`: top-level address map used by `clkctrl.c`.
- `dm816x_clks[]`: DT aliases for input and timer clocks such as `sys_clkin`, `timer_sys_ck`, and `timer_ext_ck`.
- `enable_init_clks[]`: fixed list of clocks that are force-enabled during init, notably DDR PLL outputs and `sysclk6_ck`.
- `dm816x_dt_clk_init()`: SoC entry point.

## Control flow
`dm816x_dt_clk_init()` performs the entire file’s active logic. It registers the alias table with `ti_dt_clocks_register()`, disables automatic idle for all OMAP clocks, adds generic aliases with `ti_clk_add_aliases()`, and explicitly enables the clocks named in `enable_init_clks[]`.

The rest of the file is declarative data. `clkctrl.c` later consults `dm816_clkctrl_data` based on the machine compatible string.

## Dependencies
- `clock.h` shared TI clock helpers.
- `dt-bindings/clock/dm816.h` for register offsets.
- `clkctrl.c` for actual `ti,clkctrl` registration using `dm816_clkctrl_data`.

## Integration points
- `clkctrl.c` picks `dm816_clkctrl_data` when the machine is compatible with `ti,dm816`.
- Drivers or DT consumers that expect legacy names rely on `dm816x_clks[]`.
- Early consumers of DDR clocks depend on `enable_init_clks[]` being prepared and enabled at boot.

## Risks
- The `enable_init_clks[]` list is hard-coded; if names drift from DT aliases, clock enable quietly degrades into warnings.
- Global `omap2_clk_disable_autoidle_all()` affects power behavior broadly, so changes here can alter suspend/idle characteristics.
- This file assumes DDR PLL outputs must be enabled very early; missing those can cause late failures outside the clock subsystem.

## Test/build signals
- Build signal: successful inclusion requires `dt-bindings/clock/dm816.h`.
- Runtime signal: boot logs should not contain warnings for `ddr_pll_clk1`, `ddr_pll_clk2`, `ddr_pll_clk3`, or `sysclk6_ck`.
- Runtime signal: alias-based consumers of `sys_clkin_ck` and timer clocks should resolve names without special-case code.
