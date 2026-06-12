# Research: sources/linux/drivers/clk/davinci/pll-da850.c

## Purpose
This file supplies DA850/OMAP-L138/AM18xx-specific PLL topology descriptions on top of the generic DaVinci PLL driver. It defines the clock trees, parent tables, and alias wiring for PLL0 and PLL1.

## Important APIs/Data Structures
- `struct davinci_pll_clk_info` instances `da850_pll0_info` and `da850_pll1_info` describe controller capabilities and limits.
- `SYSCLK(...)` macros instantiate `struct davinci_pll_sysclk_info` records for each SYSCLKn output.
- `struct davinci_pll_obsclk_info` for PLL0 and PLL1 defines observation clock parent tables and selector encodings.
- Entry points are `da850_pll0_init()`, `of_da850_pll0_init()`, `da850_pll1_init()`, and `of_da850_pll1_init()`.

## Control Flow
- Each init function delegates core registration to `davinci_pll_clk_register()`, then registers SYSCLK outputs, AUXCLK, OBSCLK, and fixed-factor helper clocks.
- Non-DT init wires legacy consumers with `clk_register_clkdev()` aliases such as PSC parents, async clock sources, watchdog, timers, and I2C.
- OF init maps the PLL MMIO base and forwards the topology to `of_davinci_pll_init()`, which builds child providers for `pllout`, `sysclk`, `auxclk`, and `obsclk`.

## Dependencies
- Depends on the generic PLL layer from `pll.c`/`pll.h`, DA8xx CFGCHIP syscon access, fixed-factor clock helpers, and DT MMIO helpers.
- Uses DA8xx CFGCHIP unlock bits for PLL write access.

## Integration Points
- Supplies the exact parent names expected by PSC and CFGCHIP drivers, such as `pll0_sysclk2`, `pll0_auxclk`, and `pll1_sysclk2`.
- Establishes clock aliases for legacy platform devices like `da850-psc0`, `da850-psc1`, `da850-async3-clksrc`, `i2c_davinci.1`, and `davinci-wdt`.
- `CLK_OF_DECLARE` on PLL0 makes early boot timing users available before the platform driver path runs.

## Risks
- Parent naming is part of the ABI between multiple DaVinci clock files; renaming breaks PSC/CFGCHIP consumers immediately.
- Several SYSCLK outputs are marked fixed-ratio or always-enabled, so incorrect policy changes could destabilize CPU or peripheral timing.
- OF and non-OF flows differ slightly in alias setup and early init ordering.

## Test/Build Signals
- Build signals come from DA850-specific object inclusion in Kbuild.
- Runtime validation includes successful early boot clocks from `CLK_OF_DECLARE`, correct alias resolution for PSC parents, and sane default rates for fixed-factor `async2`.
