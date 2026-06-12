# Research: sources/linux/drivers/soc/imx/Kconfig

## Purpose
This Kconfig fragment defines SoC support options for NXP i.MX8M and i.MX9 families. These options register SoC identity information with the Linux SoC bus.

## Important APIs and Data Structures
The symbols are `CONFIG_SOC_IMX8M` and `CONFIG_SOC_IMX9`, both tristate. Each depends on `ARCH_MXC || COMPILE_TEST`, defaults to `ARCH_MXC && ARM64`, and selects `SOC_BUS`; `SOC_IMX8M` also selects `ARM_GIC_V3` under a specific ARM multiplatform condition.

## Control Flow
Kconfig exposes the two options under the "i.MX SoC drivers" menu. The chosen tristate values drive the sibling Makefile's object selection.

## Dependencies
These drivers target i.MX architecture support and can be compile-tested outside it. SoC bus support is selected because the C drivers call `soc_device_register`.

## Integration Points
The Makefile builds `soc-imx8m.o` for i.MX8M and both `imx93-src.o` and `soc-imx9.o` for i.MX9. Platform and OF matching in the C files provide runtime filtering.

## Risks
Enabling these options in compile-test configurations validates only build coverage, not firmware/OCOTP/SMC behavior. Defaults rely on `ARCH_MXC && ARM64` and may not cover legacy ARM-only `soc-imx.o`, which is controlled separately by `ARCH_MXC`.

## Test and Build Signals
Configuration tests should verify symbol defaults and dependency visibility. Build tests should compile each object for `y` and `m` where applicable.
