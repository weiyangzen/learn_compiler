# Research: sources/linux/drivers/soc/tegra/fuse/Makefile

## Purpose
This Makefile selects Tegra fuse, APBMISC, and speedo support objects for the kernel build.

## Important APIs and Data Structures
The file always builds `fuse-tegra.o`, `fuse-tegra30.o`, and `tegra-apbmisc.o`. It conditionally builds Tegra20 fuse and speedo support, Tegra30/114/124 speedo support, reuses `speedo-tegra124.o` for Tegra132, and builds `speedo-tegra210.o` for Tegra210.

## Control Flow
Kbuild includes unconditional fuse core objects for all Tegra fuse builds. Architecture symbols add SoC-specific fuse or speedo calibration objects. Multiple SoC symbols can contribute objects in combined builds.

## Dependencies
The Makefile depends on `CONFIG_ARCH_TEGRA_2x_SOC`, `CONFIG_ARCH_TEGRA_3x_SOC`, `CONFIG_ARCH_TEGRA_114_SOC`, `CONFIG_ARCH_TEGRA_124_SOC`, `CONFIG_ARCH_TEGRA_132_SOC`, and `CONFIG_ARCH_TEGRA_210_SOC`.

## Integration Points
The parent Tegra Makefile always descends into `fuse/`. The objects built here provide Tegra SKU, chip ID, APBMISC, and speedo data consumed by other Tegra SoC code such as `common.c` and `flowctrl.c`.

## Risks
Wrong object selection can break process/speedo detection or chip ID helpers, which affects OPP filtering, power management, and SoC-specific workarounds. Reusing `speedo-tegra124.o` for Tegra132 is intentional and should not be split without checking shared behavior.

## Test and Build Signals
Representative builds should confirm unconditional fuse objects are present and SoC-specific speedo objects appear for their architecture symbols. Runtime signals include valid `tegra_sku_info`, correct chip ID reporting, and dependent drivers choosing appropriate OPP or flowctrl behavior.
