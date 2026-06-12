# Research: sources/linux/drivers/clk/thead/Kconfig

## Purpose
This Kconfig entry enables the TH1520 AP clock controller driver for T-HEAD systems.

## Important APIs/Data Structures
- Defines `CONFIG_CLK_THEAD_TH1520_AP` as a `bool`.
- Depends on `ARCH_THEAD || COMPILE_TEST` and `64BIT`.
- Selects `REGMAP_MMIO`, which the implementation uses for register access.

## Control Flow
This file affects only configuration-time flow:
1. The symbol becomes selectable under T-HEAD or cross-build test configurations on 64-bit kernels.
2. When enabled, the sibling Makefile adds `clk-th1520-ap.o` to the build.

## Dependencies
- Kconfig system.
- Regmap MMIO support via the selected symbol.

## Integration Points
- Hooks directly into `drivers/clk/thead/Makefile`.
- The help text matches the implementation’s dual role: AP subsystem clocks plus several PLLs and video-output clocks.

## Risks
- The symbol is `bool`, not `tristate`, so it can only be built-in. That is consistent with SoC clock-controller expectations but removes module test flexibility.
- The configuration entry names only the AP subsystem, while the implementation also exposes a VO-compatible clock provider; maintainers must keep the description aligned.

## Test/Build Signals
- Primary signal is that a 64-bit T-HEAD or `COMPILE_TEST` build compiles successfully.
- No runtime tests are declared here.
