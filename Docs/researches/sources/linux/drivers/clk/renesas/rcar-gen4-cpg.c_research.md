# Research: sources/linux/drivers/clk/renesas/rcar-gen4-cpg.c

## Purpose
Implements the R-Car Gen4 clock registration logic, extending the Gen3 pattern with fractional PLL support. The file contains custom logic for fixed and variable fractional 8.25 and 9.24 PLLs, custom Z-clock programming, and a switch-based dispatcher that interprets Gen4-specific `cpg_core_clk` type codes.

## Important APIs and Data Structures
- `struct cpg_pll_clk` models PLLs with separate CR0/CR1 registers and a PLLECR status bit.
- `cpg_pll_8_25_clk_*` and `cpg_pll_9_24_clk_recalc_rate()` implement fractional PLL calculations.
- `cpg_z_clk_register()` handles Z0/Z1/ZG-style clocks with FRQCRC0/FRQCRC1/FRQCRB bitfield placement.
- `cpg_rpcsrc_div_table` supports the RPC source divider case.
- Init-time globals `cpg_pll_config`, `cpg_clk_extalr`, and `cpg_mode` feed later registration.

## Control Flow
- `rcar_gen4_cpg_init()` captures PLL configuration, EXTALR ID, and mode pins.
- `rcar_gen4_cpg_clk_register()` fetches the parent and dispatches by `core->type`.
- Fixed-factor cases use stored multipliers/dividers or read PLL register state for `PLL2X_3X`.
- Fractional PLL cases call `cpg_pll_clk_register()` with different `clk_ops` tables depending on whether the PLL is fixed or variable and whether it is 8.25 or 9.24 format.
- Variable 8.25 PLLs can update NI/NF values and poll PLLECR; variable 9.24 is explicitly not supported yet and falls back to fixed-rate behavior.
- SDSRC derives a divisor from `CPG_SD0CKCR1`, while SD/RPC helpers reuse shared library constructors.

## Dependencies
- Depends on `renesas-cpg-mssr.h`, `rcar-gen4-cpg.h`, and `rcar-cpg-lib.h`.
- Uses `readl_poll_timeout()` for PLL completion polling.
- Shares the common helper library with Gen3 for register RMW and SD/RPC composite clocks.

## Integration Points
- Exported functions: `rcar_gen4_cpg_clk_register()` and `rcar_gen4_cpg_init()`.
- Consumed by SoC-specific Gen4 clock descriptions through the generic Renesas CPG/MSSR framework.
- Shared library integration covers SDH, SD, RPC, and RPCD2 clock creation.

## Risks
- Fractional PLL programming is mathematically denser than earlier generations and is an obvious regression hotspot.
- `CLK_TYPE_GEN4_PLL_V9_24` is intentionally treated as fixed-rate for now, so future callers may assume more functionality than exists.
- Z-clock register selection depends on offset ranges crossing multiple FRQCR registers; a bad offset encoding would target the wrong bank.

## Test and Build Signals
- Build signals include multiple custom `clk_ops` tables, exported init/register functions, and the explicit comment about unsupported variable 9.24 programming.
- Runtime validation should cover fractional PLL recalc and set-rate paths, SDSRC interpretation, Z-clock transitions, and RPC/SD suspend-resume preservation via shared notifiers.
- PLL programming success is observable through rate reporting and absence of timeout/EBUSY errors during transitions.
