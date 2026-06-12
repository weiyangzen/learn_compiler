# Research: sources/linux/drivers/clk/ti/clk-3xxx.c

## Purpose
This file contains OMAP3/AM35xx clock initialization logic plus several SoC-specific `clk_hw_omap_ops` implementations for unusual IDLEST and companion-clock behavior.

## Important APIs/Data Structures
- Custom clock ops blocks:
  - `clkhwops_omap3430es2_iclk_ssi_wait`
  - `clkhwops_omap3430es2_dss_usbhost_wait`
  - `clkhwops_omap3430es2_iclk_dss_usbhost_wait`
  - `clkhwops_omap3430es2_iclk_hsotgusb_wait`
  - `clkhwops_am35xx_ipss_module_wait`
  - `clkhwops_am35xx_ipss_wait`
- Alias tables `omap3xxx_clks[]`, `omap36xx_omap3430es2plus_clks[]`, `omap3430es1_clks[]`, `omap36xx_am35xx_omap3430es2plus_clks[]`, and `am35xx_clks[]`.
- Boot helper `omap3_clk_lock_dpll5()` applies the USB-host erratum workaround.

## Control Flow
The file has two kinds of logic:
1. Small per-clock helper functions compute nonstandard IDLEST register/bit locations for SSI, DSS, USBHOST, HSOTGUSB, and AM35xx IPSS modules so the generic OMAP clock enable path can wait on the correct status bits.
2. `omap3xxx_dt_clk_init()` registers the alias sets appropriate to the selected SoC/revision, disables autoidle, adds aliases, enables required boot clocks, logs rates, and locks DPLL5 on all but OMAP3430 ES1.

`omap3430_dt_clk_init()`, `omap3630_dt_clk_init()`, and `am35xx_dt_clk_init()` are thin wrappers selecting the right `soc_type`.

## Dependencies
- TI OMAP clock core and `struct clk_hw_omap`.
- TI DT alias registration.
- Clock names for DPLL5 and legacy consumers.

## Integration Points
- Extends the generic OMAP clock framework with revision-specific wait logic instead of duplicating full clock drivers.
- The DPLL5 workaround directly protects USB host operation on affected OMAP3 parts.
- Alias tables preserve compatibility for legacy device drivers and hwmod-based code.

## Risks
- The helper ops rely on hard-coded register-offset rewrites and bit shifts derived from TRM quirks; they are easy to break with refactors.
- `omap3_clk_lock_dpll5()` uses imperative clock lookups and rate programming during init, so failures here can show up as later USB instability rather than immediate probe failure.

## Test/Build Signals
- Build signal is successful OMAP3/AM35xx compilation.
- Runtime signals include correct clock-enable waits for affected modules and stable USB host after the DPLL5 workaround runs.
- No direct tests are present.
