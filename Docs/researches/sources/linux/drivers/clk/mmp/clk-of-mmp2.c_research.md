# Research: sources/linux/drivers/clk/mmp/clk-of-mmp2.c

## Purpose
- Defines the DT-driven top-level clock, reset, and power-domain setup for Marvell MMP2 and MMP3 SoCs.

## Important APIs/Data Structures
- `struct mmp2_clk_unit` extends `struct mmp_clk_unit` with MMIO bases, SoC model selection, and generic PM domain storage.
- Large static descriptor arrays define fixed-rate roots, PLLs, fixed factors, muxes, dividers, gates, and reset mappings.
- `mmp2_main_clk_init()`, `mmp2_apb_periph_clk_init()`, `mmp2_axi_periph_clk_init()`, `mmp2_clk_reset_init()`, and `mmp2_pm_domain_init()` split initialization by function block.

## Control Flow
- `mmp2_clk_init()` allocates the unit, detects MMP2 versus MMP3 from DT compatibility, maps MPMU/APMU/APBC regions, initializes PM domains, creates the onecell provider, then registers root and peripheral clocks and resets.
- Main-clock setup registers fixed roots, PLLs, factors for UART/I2S, and ACGR-controlled gates.
- APB and AXI setup attach muxes, mix clocks, dividers, and gates, with MMP3-specific branches for extra PLLs, GPU paths, and camera domain support.

## Dependencies
- Consumes `dt-bindings/clock/marvell,mmp2.h` and `dt-bindings/power/marvell,mmp2.h`.
- Depends on local helpers from `clk.h` and `reset.h`.

## Integration Points
- Exposes a clock provider via `mmp_clk_init()`, reset provider via `mmp_clk_reset_register()`, and PM domains via `of_genpd_add_provider_onecell()`.
- Uses `CLK_OF_DECLARE()` for early boot registration on `marvell,mmp2-clock` and `marvell,mmp3-clock`.

## Risks
- This file centralizes many register maps and parent tables; a descriptor error can mis-wire large parts of the clock tree.
- Some clocks are registered without storing their handles in `clk_table`, so downstream lookup relies on names rather than IDs.

## Test/Build Signals
- Build signal: early-init object, not a module or platform driver.
- Runtime signal: prints explicit mapping failures for MPMU/APMU/APBC regions; registration helpers log per-clock failures.
