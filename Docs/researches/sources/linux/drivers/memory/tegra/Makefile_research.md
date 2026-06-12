# Research: sources/linux/drivers/memory/tegra/Makefile

## Purpose
This Makefile builds the common Tegra memory controller object and the per-generation EMC drivers.

## Important APIs and Data Structures
`tegra-mc-y := mc.o` defines the common composite object. Architecture-gated additions append per-SoC data files such as `tegra20.o`, `tegra30.o`, `tegra114.o`, `tegra124.o`, `tegra210.o`, `tegra186.o`, `tegra194.o`, `tegra234.o`, and `tegra264.o`. Standalone EMC object mappings include Tegra20, Tegra30, Tegra124, Tegra210, and Tegra186-family EMC objects.

## Control Flow
Kbuild first composes `tegra-mc.o` from `mc.o` and any SoC data objects enabled by architecture symbols. It then links that composite when `CONFIG_TEGRA_MC` is enabled. EMC object rules are evaluated independently from their Kconfig symbols or architecture symbols.

## Dependencies
The dependency source is `sources/linux/drivers/memory/tegra/Kconfig` plus architecture symbols such as `CONFIG_ARCH_TEGRA_114_SOC`. The Tegra210 EMC driver has its own composite, `tegra210-emc-y`, combining core and clock-change sequence files.

## Integration Points
This file connects `mc.c` with SoC data files such as `tegra114.c`, which provide `struct tegra_mc_soc` definitions consumed by the common MC OF match table. It also builds `tegra124-emc.c` when `CONFIG_TEGRA124_EMC` is selected.

## Risks
Common MC support for a compatible depends on both `CONFIG_TEGRA_MC` and the matching architecture data object being appended. The ARCH_TEGRA_194/234/264 EMC rules all reuse `tegra186-emc.o`, so changes to that source can affect multiple SoC families. Composite-object ordering matters for symbols referenced by `mc.c`.

## Test and Build Signals
Build logs should show `tegra-mc.o` assembled from the expected SoC data objects for the target config. Enabling `CONFIG_TEGRA124_EMC` should build `tegra124-emc.o`; enabling `CONFIG_TEGRA210_EMC` should build the two-part `tegra210-emc.o`. Link errors for missing `tegra*_mc_soc` symbols indicate architecture/Makefile guard mismatches.
