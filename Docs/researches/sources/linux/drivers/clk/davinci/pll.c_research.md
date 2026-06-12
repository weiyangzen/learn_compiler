# Research: sources/linux/drivers/clk/davinci/pll.c

## Purpose
This file is the reusable PLL controller implementation for TI DaVinci SoCs. It models PLL output, optional pre/post dividers, bypass/AUX/OBS clocks, SYSCLKn outputs, notifier-based synchronization, and DT/platform registration.

## Important APIs/Data Structures
- `struct davinci_pll_clk` models the main PLL output and carries MMIO base plus multiplier bounds.
- `struct davinci_pllen_clk` represents the bypass stage used to coordinate safe rate transitions.
- Public registration helpers include `davinci_pll_clk_register()`, `davinci_pll_auxclk_register()`, `davinci_pll_sysclkbp_clk_register()`, `davinci_pll_obsclk_register()`, `davinci_pll_sysclk_register()`, and `of_davinci_pll_init()`.
- Two notifier blocks, `davinci_pllen_notifier` and `davinci_pll_sysclk_notifier`, enforce hardware sequencing during rate changes.

## Control Flow
- PLL registration builds a staged clock chain: optional `oscin`, optional prediv, PLL output, optional postdiv, then `pllen`.
- Rate changes on `pllen` switch the hardware into bypass, reset and re-enable the PLL, wait for lock timing, and restore PLL mode after parent changes complete.
- SYSCLK notifiers wait for outstanding `GO` operations and trigger a new `PLLCMD_GOSET` after divider changes.
- `of_davinci_pll_init()` conditionally exposes child providers for `pllout`, `sysclk`, `auxclk`, and `obsclk`, while the platform driver chooses a SoC-specific init callback from match data or ID tables.

## Dependencies
- Relies on the common clock framework, MMIO accessors, notifier APIs, OF helpers, regmap/syscon for unlock registers, and DaVinci-specific descriptors from `pll.h`.
- Includes optional debugfs register dumping when `CONFIG_DEBUG_FS` is enabled.

## Integration Points
- Used by SoC description files such as `pll-da850.c` to realize actual clock trees.
- Exposes platform-driver and early OF entry points; `postcore_initcall()` ordering ensures PLL parents exist before PSC drivers probe.
- The exported helpers are the core ABI for DaVinci clock description files.

## Risks
- Hardware sequencing is timing-sensitive; bypass/reset/lock delays are coded from datasheet assumptions and can be fragile if reused on incompatible variants.
- Error cleanup is manual and multi-stage, so partial registration paths are easy to regress.
- Parent-rate propagation is intentionally limited to selected clocks like the ARM SYSCLK path.

## Test/Build Signals
- Build-time coverage includes both generic compilation and SoC-specific callers that reference its exported helpers.
- Runtime signals include successful probe, stable CPU/peripheral rates across reparenting, and absence of stuck `PLLSTAT_GOSTAT` or failed PLL lock behavior.
- Debugfs support provides an extra inspection path for live register validation.
