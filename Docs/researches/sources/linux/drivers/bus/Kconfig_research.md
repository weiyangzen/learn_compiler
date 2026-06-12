# Research: sources/linux/drivers/bus/Kconfig
## Purpose
This Kconfig file defines the build-time menu for Linux bus and interconnect drivers under `drivers/bus/`. It exposes the configuration symbols that enable platform-specific bus controllers, simple bridge frameworks, the Freescale/NXP fsl-mc bus, and the MHI subsystem.

## Important APIs/Data Structures
The important structures here are Kconfig symbols rather than runtime C types. Notable entries include `ARM_CCI`, `ARM_INTEGRATOR_LM`, `BRCMSTB_GISB_ARB`, `DA8XX_MSTPRI`, `FSL_MC_BUS`, and many other SoC-specific bus drivers. Dependency clauses (`depends on`), selections (`select`), defaults, and help text together define when the corresponding source files are compiled and which supporting subsystems are automatically enabled.

The file also delegates to subordinate menus with `source "drivers/bus/fsl-mc/Kconfig"` and `source "drivers/bus/mhi/Kconfig"`.

## Control Flow
There is no runtime flow in this file. Build-time control starts when the user enters the `Bus devices` menu, chooses one or more symbols, and Kconfig resolves architecture constraints, COMPILE_TEST allowances, implied helpers, and defaults. Those final symbol values then drive `drivers/bus/Makefile` and the nested `fsl-mc`/`mhi` Kconfig files.

## Dependencies
This file depends on the kernel Kconfig language and on many architecture/platform symbols defined elsewhere, such as `ARCH_BRCMSTB`, `ARCH_DAVINCI_DA8XX`, `OF`, `ARM64`, `OPTEE`, and `ARCH_LAYERSCAPE`. It also references helper subsystems like `GENERIC_MSI_IRQ`, `REGMAP`, `SUNXI_SRAM`, and `OF_DYNAMIC` through `select`.

## Integration Points
Every symbol here is consumed by `drivers/bus/Makefile` or a nested Makefile to decide which objects or subdirectories are built. The help text also serves as the policy layer that explains which driver maps to which hardware block, which matters for maintainers and defconfig authors.

The `source` statements integrate the top-level bus menu with the more specialized fsl-mc and MHI submenus, so this file is the entry point for configuring those subsystems from the general bus section.

## Risks
Configuration skew is the main risk: if symbols, help text, or Makefile mappings drift apart, a driver may become undiscoverable or misleadingly documented. Several symbols are intentionally hidden booleans selected by other subsystems, so changing dependency expressions here can alter early boot or PM behavior on whole architecture families.

Another subtle risk is overuse of `COMPILE_TEST`, which keeps coverage broad but can hide runtime-only assumptions if maintainers interpret successful cross-builds as proof of functional portability.

## Test/Build Signals
The direct build signal is whether enabling a symbol causes the expected object or subdirectory to appear in Kbuild. Indirectly, defconfig and `menuconfig` visibility of each entry validate that dependency expressions are correct. Nested inclusion of `fsl-mc` and `mhi` is also a structural signal that those submenus participate in the same bus-device configuration flow.
