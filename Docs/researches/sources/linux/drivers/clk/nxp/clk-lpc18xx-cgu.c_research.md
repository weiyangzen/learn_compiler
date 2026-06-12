# Research: sources/linux/drivers/clk/nxp/clk-lpc18xx-cgu.c

## Purpose
Implements the LPC18xx/LPC43xx Clock Generation Unit, registering oscillator sources, PLLs, integer dividers A-E, and the base clocks that feed the rest of the SoC.

## Important APIs/Data Structures
- `clk_src_names[]` and `clk_base_names[]` define the stable names used by downstream providers and consumers.
- `struct lpc18xx_cgu_src_clk_div`, `struct lpc18xx_cgu_base_clk`, and `struct lpc18xx_cgu_pll_clk` model the three major CGU clock classes.
- `lpc18xx_pll0_*` helpers implement the nontrivial PLL0 MDEC/MSEL encoding and rate programming rules from the user manual.
- `lpc18xx_cgu_register_pll()`, `lpc18xx_cgu_register_div()`, and `lpc18xx_register_base_clk()` each create composite clocks from mux, rate, and gate pieces.
- `lpc18xx_cgu_init()` is the early DT entry point that registers the full source and base-clock graph.

## Control Flow
The init path maps the CGU registers, registers the fixed IRC and gated crystal oscillator first, then all PLL source clocks, then the integer divider clocks, and finally the base clocks. A one-cell provider exports the base-clock array because those are the handles other blocks need.

## Dependencies
Depends on DT parent clocks for the main oscillator, CCF composite helpers, direct MMIO access, and the LPC18xx clock binding IDs used to name source and base clocks consistently.

## Integration Points
This provider is the root of LPC18xx clocking. The CCU branches consume the named base clocks, and peripherals depend on the base-clock provider returned by `of_clk_add_provider()`.

## Risks
PLL0USB and PLL0AUDIO use special manual encoding logic while PLL1 is read-only from CCF's perspective, so the file mixes programmable and observational rate models. There is a duplicated `PLL1` entry in the static PLL descriptor table, which is harmless only if the intended hardware topology and consumer expectations match that duplication.

## Test/Build Signals
Build coverage is `CONFIG_ARCH_LPC18XX`. Runtime checks should verify source-clock registration, PLL0 rate programming and lock behavior, base-clock phandle lookups, and CCU consumers receiving the expected parent names and rates.
