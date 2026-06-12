# Research: sources/linux/drivers/clk/mmp/clk-pxa1908-mpmu.c

## Purpose
- Implements the PXA1908 MPMU root clock driver, publishing fixed oscillators, fixed PLL1 derivatives, and the programmable UART PLL factor clock.

## Important APIs/Data Structures
- Static `fixed_rate_clks[]` defines `clk32`, `vctcxo`, and several PLL1 root rates.
- `fixed_factor_clks[]` derives the standard divided PLL1 family such as `pll1_d2`, `pll1_d48`, and `pll1_117`.
- `uart_factor_masks` and `uart_factor_tbl` define the single supported UART fractional configuration.

## Control Flow
- Probe allocates state, maps the MPMU block, initializes a onecell provider sized for `MPMU_NR_CLKS`, and calls `pxa1908_pll_init()`.
- `pxa1908_pll_init()` registers the fixed roots/factors and then creates `uart_pll` as a factor clock sourced from `pll1_d4`.

## Dependencies
- Uses `linux/units.h` for MHz constants, shared MMP clock helpers, and `dt-bindings/clock/marvell,pxa1908.h`.

## Integration Points
- Exposed through `module_platform_driver()` for `marvell,pxa1908-mpmu`.
- Provides parent clock names expected by the PXA1908 APBC/APMU child drivers.

## Risks
- `uart_pll` is registered but not stored in the exported onecell clock table, so consumers depend on clock name resolution.
- Root frequencies are hardcoded fixed rates; any silicon or boot firmware variant with different PLL programming would not be reflected here.

## Test/Build Signals
- Build signal: OF-bound platform driver.
- Runtime signal: probe surfaces mapping/allocation failures and shared helpers report per-clock registration issues.
