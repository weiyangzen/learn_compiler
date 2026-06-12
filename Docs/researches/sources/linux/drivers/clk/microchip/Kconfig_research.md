# Research: sources/linux/drivers/clk/microchip/Kconfig

## Purpose
This Kconfig file exposes the Microchip clock-driver entry points under `drivers/clk/`, specifically the PIC32 common clock core and the PolarFire SoC clock driver family. It decides when the corresponding source files are available to the build.

## Important APIs/Data Structures
The substantive items are the boolean symbols `COMMON_CLK_PIC32` and `MCHP_CLK_MPFS`. `COMMON_CLK_PIC32` is a derived symbol enabled automatically when generic common clock support and `MACH_PIC32` are both present. `MCHP_CLK_MPFS` is a user-visible option for PolarFire SoC support with dependencies on `ARCH_MICROCHIP || COMPILE_TEST`, `MFD_SYSCON`, and selected helper subsystems such as `AUXILIARY_BUS` and `REGMAP_MMIO`.

## Control Flow
Build control flows from these symbols into the matching Makefile. Selecting or defaulting `MCHP_CLK_MPFS` causes the MPFS provider objects to compile; satisfying the PIC32 machine condition enables the reusable PIC32 core and board-specific driver path. The help text documents intent but there is no runtime behavior here.

## Dependencies
It depends on the Linux Kconfig system, the global `COMMON_CLK` symbol, PIC32 machine support, and PolarFire prerequisites like `MFD_SYSCON`. Those dependencies mirror the implementation choices in `clk-core.c`, `clk-mpfs.c`, and `clk-mpfs-ccc.c`.

## Integration Points
The symbols here are consumed directly by `drivers/clk/microchip/Makefile`. They also shape configuration menus seen by kernel builders and CI systems, especially `COMPILE_TEST` builds that validate MPFS code on non-Microchip architectures.

## Risks
Kconfig mistakes can hide drivers entirely or allow them to build without required infrastructure. In this file the main risk is configuration skew: for example, if an implementation later depends on something not expressed here, `COMPILE_TEST` or allyesconfig builds may fail unexpectedly.

## Test/Build Signals
The primary signal is whether `make menuconfig` exposes `MCHP_CLK_MPFS` under the expected conditions and whether the Makefile includes the right objects when the symbols are set. `randconfig`, `all*config`, and `COMPILE_TEST` builds are the normal validation path for a file like this.
