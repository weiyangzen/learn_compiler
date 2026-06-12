# Research: sources/linux/drivers/soc/tegra/Makefile

## Purpose
This Makefile controls which core Tegra SoC support objects and subdirectories are built.

## Important APIs/data structures
It always descends into `fuse/` and `cbb/`, always builds `common.o`, and conditionally builds `flowctrl.o`, `pmc.o`, Tegra20/30 regulator couplers, and `ari-tegra186.o`.

## Control flow
Kbuild evaluates each `obj-y` and `obj-$(CONFIG_...)` assignment. The subdirectories contain their own conditional rules, so unconditional descent into `cbb/` does not necessarily build CBB objects unless `CONFIG_SOC_TEGRA_CBB` is enabled.

## Dependencies
The file depends on symbols declared in `sources/linux/drivers/soc/tegra/Kconfig` and on object basenames matching source files.

## Integration points
It connects architecture selections to low-level Tegra runtime components: fuse identity, common OPP helpers, flow controller, PMC, voltage couplers, and Tegra186 ARI panic reporting.

## Risks
Because `common.o` and fuse support are always built under the Tegra directory, changes there affect all Tegra configurations. Conditional object mistakes can break early boot power handling or omit SoC-specific error diagnostics.

## Test/build signals
Build multiple Tegra configs and inspect that expected objects appear: `flowctrl.o` with `SOC_TEGRA_FLOWCTRL`, `pmc.o` with `SOC_TEGRA_PMC`, and `ari-tegra186.o` only with `ARCH_TEGRA_186_SOC`.
