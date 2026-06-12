# Research: sources/linux/drivers/thermal/tegra/Makefile

## Purpose
This Makefile maps the Tegra thermal Kconfig symbols to the objects that implement each driver, including the common and SoC-specific pieces of the SOCTHERM composite module.

## Important APIs and Data Structures
The important build targets are `tegra-soctherm.o`, `tegra-bpmp-thermal.o`, and `tegra30-tsensor.o`. `tegra-soctherm-y` always includes `soctherm.o` and `soctherm-fuse.o`, and conditionally adds SoC data objects for Tegra114, Tegra124, Tegra132, and Tegra210.

## Control Flow
Kbuild includes objects according to `obj-$(CONFIG_...)`. If `CONFIG_TEGRA_SOCTHERM` is enabled, Kbuild links a composite `tegra-soctherm` object from common SOCTHERM code plus whichever `CONFIG_ARCH_TEGRA_*_SOC` files are selected. BPMP and Tegra30 drivers build as single-object modules.

## Dependencies
The file depends on `CONFIG_TEGRA_SOCTHERM`, `CONFIG_TEGRA_BPMP_THERMAL`, `CONFIG_TEGRA30_TSENSOR`, and the architecture-specific Tegra SoC symbols. It also assumes the data objects export the `tegra*_soctherm` descriptors referenced from `soctherm.c` and `soctherm.h`.

## Integration Points
This file is the link-time bridge between the Kconfig menu and the runtime OF match tables. The composite SOCTHERM module only recognizes compatibles whose descriptor object was linked into the module.

## Risks
If a compatible is present in DT but the matching architecture object is not linked, the common driver will not expose that match entry. Conversely, compile-test builds may compile common code without exercising all descriptor combinations.

## Test and Build Signals
Build tests should confirm `tegra-soctherm.o` contains `soctherm.o` and `soctherm-fuse.o` plus selected SoC tables, and that `tegra-bpmp-thermal.o` and `tegra30-tsensor.o` appear only when their Kconfig symbols are enabled. Link failures around `tegra114_soctherm`, `tegra124_soctherm`, `tegra132_soctherm`, or `tegra210_soctherm` indicate a Makefile/header guard mismatch.
