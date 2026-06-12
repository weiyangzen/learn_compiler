# Research: sources/linux/drivers/clk/renesas/clk-sh73a0.c

## Purpose
This file implements standalone CPG clock registration for the SH73A0 platform. It decodes PLL and divider state from hardware registers, initializes SDHI clocks to a known state, and exposes named clocks through an OF provider.

## Important APIs/Data Structures
- `struct sh73a0_cpg` holds clock-provider state and a divider lock.
- `div4_clks[]`, `div4_div_table[]`, and `z_div_table[]` define supported divider outputs and legal ratio encodings.
- `sh73a0_cpg_register_clock()` handles `main`, `pll*`, `dsi*phy`, `z`, and standard div4 outputs.

## Control Flow
`sh73a0_cpg_clocks_init()` allocates onecell state, maps the register block, programs the SDHI clock registers to a known value, registers all named clocks from DT, and publishes the OF provider through `CLK_OF_DECLARE`.

## Dependencies
It depends on CCF fixed-factor and divider-table registration, OF helpers, MMIO register access, and the generic Renesas clock framework.

## Integration Points
The DT compatible is `renesas,sh73a0-cpg-clocks`. Downstream SH73A0 devices consume the named clock outputs, and the standalone clock provider is part of early platform initialization.

## Risks
This file mixes static clock registration with side-effectful SDHI initialization writes, so it is not a pure descriptor. DSI PHY multiplier handling and PLL enable-bit interpretation are also hardware-specific and easy to get wrong.

## Test/Build Signals
Build signals are successful CCF and OF integration. Runtime signals include valid provider registration, expected PLL/divider rates, and working SDHI consumers after the forced known-state setup.
