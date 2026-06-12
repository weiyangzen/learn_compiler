# Research: sources/linux/drivers/soc/imx/Makefile

## Purpose
This Makefile maps i.MX SoC configuration symbols to their driver objects.

## Important APIs and Data Structures
For ARM builds, `obj-$(CONFIG_ARCH_MXC) += soc-imx.o`. `CONFIG_SOC_IMX8M` builds `soc-imx8m.o`, and `CONFIG_SOC_IMX9` builds both `imx93-src.o` and `soc-imx9.o`.

## Control Flow
Kbuild conditionally includes the legacy ARM `soc-imx.o` only when `CONFIG_ARM=y`. The i.MX8M and i.MX9 objects follow their respective Kconfig symbols.

## Dependencies
The file depends on `CONFIG_ARM`, `CONFIG_ARCH_MXC`, `CONFIG_SOC_IMX8M`, and `CONFIG_SOC_IMX9`.

## Integration Points
It connects generic legacy i.MX SoC registration, i.MX8M SoC registration, and i.MX9 SRC/SoC registration drivers to the kernel build.

## Risks
The i.MX9 option builds two objects as a unit, so failures in the simple SRC populate driver affect the SoC identity driver build target. Legacy ARM i.MX SoC registration is excluded on non-ARM builds even if `ARCH_MXC` appears elsewhere.

## Test and Build Signals
Build matrix checks should cover ARM legacy, ARM64 i.MX8M, and ARM64 i.MX9 configurations and confirm expected object inclusion.
