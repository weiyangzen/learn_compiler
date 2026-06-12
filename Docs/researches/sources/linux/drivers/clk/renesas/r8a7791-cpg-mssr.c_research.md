# Research: sources/linux/drivers/clk/renesas/r8a7791-cpg-mssr.c

## Purpose
- Provides the Gen2 CPG/MSSR description for `r8a7791`, while also carrying a compatibility-specific adjustment for the closely related `r8a7793`.
- Supplies the clock tree, module gates, critical-module list, and mode-pin PLL decoding used by the shared Renesas clock framework.

## Important APIs/Data Structures
- `r8a7791_core_clks[]` is intentionally non-const `__initdata` because probe-time code may patch one divider.
- The core table defines `extal`/`usb_extal`, PLL0/PLL1/PLL3, base clocks such as `z`, `adsp`, `sdh`, `sd0`, `qspi`, and `rcan`, plus fixed and DIV6 outputs.
- `r8a7791_mod_clks[]` and `r8a7791_crit_mod_clks[]` describe module gating and critical always-on clocks.
- `cpg_pll_configs[]` stores the Gen2 mode-pin PLL matrix.
- `r8a7791_cpg_mssr_info` exports metadata and callbacks.

## Control Flow
- `r8a7791_cpg_mssr_init()` reads mode pins and picks a PLL profile just like other Gen2 drivers.
- It then checks the bound device node with `of_device_is_compatible(np, "renesas,r8a7793-cpg-mssr")`.
- For the `r8a7793` compatible, it walks `r8a7791_core_clks[]` and changes the `ZG` divider from 1/3 to 1/5 before calling `rcar_gen2_cpg_init()`.
- The common Gen2 registration path then creates clocks and module gates from the possibly patched metadata.

## Dependencies
- Depends on `linux/of.h` in addition to the usual Gen2 CPG/MSSR headers because probe behavior varies by compatible string.
- Uses `renesas-cpg-mssr.h`, `rcar-gen2-cpg.h`, `rcar-rst.h`, and `dt-bindings/clock/r8a7791-cpg-mssr.h`.

## Integration Points
- Integrates both `r8a7791` and the `r8a7793`-compatible binding path without duplicating the whole driver file.
- DT consumers use the exported IDs from the binding header, while the compatible string selects the divider fixup at runtime.
- MSSR gate data feeds the common Renesas reset/clock-management flow for serial, media, storage, and timer devices.

## Risks
- The runtime mutation of `r8a7791_core_clks[]` is unusual; if another path assumes const data or the lookup misses `ZG`, only one compatible variant breaks.
- Supporting two compatibles from one file reduces duplication but makes compatibility-dependent behavior easier to overlook.
- As with other Gen2 drivers, a wrong PLL table or module entry affects many subsystems at once.

## Test/Build Signals
- Build signal is successful compilation with OF support and Gen2 helper APIs.
- Runtime validation should cover both `r8a7791` and `r8a7793` compatibles, specifically checking the `ZG` rate difference on the latter.
- Additional practical signals are normal timer, SDHI, serial, and media-device probe behavior during boot.
