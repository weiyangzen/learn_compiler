# Research: sources/linux/arch/arm/mach-shmobile/Makefile

## Purpose
This Makefile is the build map for Renesas ARM machine support in the directory. It assigns common timer code, per-SoC setup objects, shared SMP boot-vector support, suspend code, and Gen2-specific quirk objects to their corresponding Kconfig symbols.

## Important APIs/Data Structures
Its main data structures are make variables and object lists: `obj-y`, `cpu-y`, and `smp-y`. Notable couplings include `setup-rcar-gen2.o platsmp-apmu.o $(cpu-y)` for `CONFIG_ARCH_RCAR_GEN2`, and the reuse of `headsmp*.S` plus `platsmp*.c` across several SMP-capable SoCs.

## Control Flow
The control flow is build-time selection: common timer support is always built for the directory, machine setup objects are selected by per-SoC configs, and `CONFIG_SMP` pulls in the architecture-specific secondary-CPU bring-up code. `CONFIG_SUSPEND` independently adds generic suspend support, while Gen2 adds extra PM and regulator-quirk code.

## Dependencies
It depends on the Kconfig symbols defined in the Renesas architecture configuration and on the named source files exporting the machine descriptors and SMP operations expected by ARM core code. One explicit build dependency is the `-march=armv7-a` flag for `setup-rcar-gen2.o`.

## Integration Points
This file is the build-level integration hub for everything else in `mach-shmobile`. It decides which setup files pair with which headers and whether common helpers like `platsmp.c`, `headsmp.S`, or `suspend.c` are linked into a given kernel.

## Risks
Incorrect object selection can create missing-machine-descriptor builds or accidentally link incompatible SMP back ends. Because many SoCs share helpers with small differences, a wrong `smp-y` composition can be subtle and only fail at secondary CPU boot time.

## Test/Build Signals
The main signal is successful compilation and linkage for each `CONFIG_ARCH_*` variant. Runtime confirmation comes from the expected machine descriptor and SMP code being present for the chosen compatible string.
