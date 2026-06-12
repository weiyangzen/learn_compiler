# Research: sources/linux/drivers/clk/tegra/Kconfig

## Purpose
Defines Tegra clock-driver configuration symbols that gate compilation of BPMP-backed clocks, DFLL support, and an internal EMC-related option.

## Important APIs/data structures
- `config CLK_TEGRA_BPMP`: enabled when `TEGRA_BPMP` is present.
- `config TEGRA_CLK_DFLL`: enabled on Tegra114/124/210-class SoCs and selects `PM_OPP`.
- `config TEGRA124_CLK_EMC`: boolean symbol used elsewhere in the Tegra clock build.

## Control flow
This file has no runtime control flow. Kconfig evaluation determines which Tegra clock source files become reachable through the Makefile and which subsystems, such as OPP support, are selected automatically.

## Dependencies
- Kconfig symbols `TEGRA_BPMP`, `ARCH_TEGRA_114_SOC`, `ARCH_TEGRA_124_SOC`, `ARCH_TEGRA_210_SOC`, and `PM_OPP`.

## Integration points
- `CLK_TEGRA_BPMP` controls inclusion of `clk-bpmp.o`.
- `TEGRA_CLK_DFLL` controls inclusion of DFLL-specific clock code and ensures OPP support is available.
- `TEGRA124_CLK_EMC` is consumed by the Tegra clock Makefile to include EMC-specific code.

## Risks
- Misconfigured dependencies could silently omit major clock subsystems from a build.
- `def_bool y` means these symbols enable automatically once dependencies are met, so platform integrators may get more code than expected.

## Test/build signals
- Build-time signal is whether the expected Tegra clock objects are compiled.
- There are no tests in the file; `make menuconfig` visibility and downstream object selection are the meaningful checks.
