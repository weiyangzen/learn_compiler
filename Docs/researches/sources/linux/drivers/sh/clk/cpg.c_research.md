# Research: sources/linux/drivers/sh/clk/cpg.c

## Purpose
Provides helper operations for SuperH Clock Pulse Generator clocks, including module-stop gates, div4/div6 clocks, reparentable dividers, and FSI divider clocks.

## Important APIs/Data Structures
Important ops tables are `sh_clk_mstp_clk_ops`, `sh_clk_div_clk_ops`, `sh_clk_div_enable_clk_ops`, `sh_clk_div6_reparent_clk_ops`, `sh_clk_div4_reparent_clk_ops`, and `fsidiv_clk_ops`. Exported registration helpers include `sh_clk_mstp_register`, `sh_clk_div6_register`, `sh_clk_div6_reparent_register`, `sh_clk_div4_register`, `sh_clk_div4_enable_register`, `sh_clk_div4_reparent_register`, and `sh_clk_fsidiv_register`.

## Control Flow
MSTP enable clears the module-stop bit and optionally polls a status register; disable sets the bit. Divider registration allocates per-clock frequency tables, assigns ops/private divider tables, registers each clock, and optionally initializes the parent from hardware selector bits. Recalc rebuilds frequency tables from parent rate and reads divisor selector bits. Set-rate finds the matching table index, updates the hardware field, and optionally calls a kick hook. Reparentable div4/div6 clocks update selector bits and rebuild tables. FSI divider registration creates dedicated mappings and programs divider enable/rate values.

## Dependencies
Depends on legacy SH clock core APIs from `core.c`, `<linux/sh_clk.h>` divider table definitions, MMIO accessors, cpufreq frequency tables, and platform-provided clock arrays.

## Integration Points
Platform clock initialization code calls these `__init` helpers to register concrete CPG clocks. The resulting clocks are consumed through the legacy `clk_*` API and can inherit mapping/parent behavior from `core.c`.

## Risks
Register width flags must match hardware, or reads/writes will be wrong. Divisor table indexes are hardware ABI and must stay aligned with selector bits. Div6 stop/start has special handling for `CLK_MASK_DIV_ON_DISABLE`. Parent initialization can fail if selector width or table size is invalid. FSI divider mapping allocations are per clock and need successful `clk_register`.

## Test/Build Signals
Build with `CONFIG_SH_CLK_CPG`. Runtime coverage should include MSTP status timeout, div4/div6 recalc and set-rate, parent selection, CKSTP enable/disable, FSI divider rate programming, and registration failure cleanup expectations.
