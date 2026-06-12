# Research: sources/linux/drivers/clk/imx/Kconfig

## Purpose
Defines the Kconfig surface for the i.MX common clock subsystem and the SoC-specific clock drivers covered by this directory.

## Important APIs/Data Structures
Introduces `MXC_CLK` as the shared library-style core and `MXC_CLK_SCU` for SCU-backed variants, then declares per-SoC symbols such as `CLK_IMX1`, `CLK_IMX25`, `CLK_IMX27`, `CLK_IMX31`, `CLK_IMX35`, and newer i.MX8/i.MX9 options.

## Control Flow
No runtime control flow; the symbols decide which objects in `Makefile` are compiled and linked. Several entries use `def_bool` for legacy SoCs, while newer SoCs are tristates with help text and extra dependency/select clauses.

## Dependencies
Depends on `ARCH_MXC` or `COMPILE_TEST` for most drivers, with additional SCU, ARM64, or `AUXILIARY_BUS` dependencies for newer variants.

## Integration Points
This file is the build-time entry point tying architecture configuration to the core `mxc-clk` object and each SoC implementation file.

## Risks
The mix of `def_bool` and tristate symbols reflects historical layering; changing them can alter whether a driver is built-in versus modular. Dependency mistakes here can make runtime code unreachable even if the source compiles.

## Test/Build Signals
Primary signals are successful configuration visibility for supported SoCs and correct object inclusion through the companion Makefile.
