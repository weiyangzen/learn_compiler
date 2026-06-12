# Research: sources/linux/drivers/clk/ti/clk-2xxx.c

## Purpose
This file provides OMAP2-family clock initialization glue. It is mostly a table of DT clock aliases plus a small boot-time init sequence for OMAP2420 and OMAP2430.

## Important APIs/Data Structures
- `omap2xxx_clks[]`, `omap2420_clks[]`, and `omap2430_clks[]` are alias tables mapping legacy consumer names to DT clock names.
- `enable_init_clks[]` names clocks that must be enabled during early boot.
- Entry points: `omap2420_dt_clk_init()` and `omap2430_dt_clk_init()`, both funneled through `omap2xxx_dt_clk_init()`.

## Control Flow
`omap2xxx_dt_clk_init()`:
1. Registers the base OMAP2 alias table.
2. Registers either the OMAP2420- or OMAP2430-specific aliases.
3. Calls `omap2xxx_clkt_vps_init()` to initialize clockdomain/VP support.
4. Disables autoidle globally.
5. Enables a small set of required boot clocks.
6. Logs the crystal, DPLL, and MPU rates.

The per-SoC wrappers just select the `soc_type`.

## Dependencies
- TI DT clock alias registration via `ti_dt_clocks_register()`.
- OMAP2 clock core helpers such as `omap2_clk_disable_autoidle_all()` and `omap2_clk_enable_init_clocks()`.
- Legacy `clk_get_sys()` lookups for informational rate printing.

## Integration Points
- Acts as the SoC-specific boot entry used by OMAP2 platform setup code.
- The large alias arrays preserve compatibility for older drivers that still look up clocks by legacy names.

## Risks
- The file relies on stringly typed clock names everywhere; alias drift or rename regressions are easy to introduce.
- It is mostly data driven, so many failures only appear when a particular legacy consumer probes.

## Test/Build Signals
- Build signal is successful inclusion in `CONFIG_ARCH_OMAP2` TI clock builds.
- Runtime signals include successful alias registration and sane boot log rate output.
- No direct tests exist.
