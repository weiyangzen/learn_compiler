# Research: sources/linux/arch/arm/boot/dts/cnxt/Makefile

## Purpose
Registers the Digicolor/CNXT Equinox board DTB for ARM builds.

## Important APIs/Data Structures
Its only data structure is `dtb-$(CONFIG_ARCH_DIGICOLOR) += cx92755_equinox.dtb`, repeated twice.

## Control Flow
The board DTB is included when `CONFIG_ARCH_DIGICOLOR` is enabled. Duplicate listing adds the same target name twice to the variable.

## Dependencies
Depends on the Equinox DTS source and generic Kbuild DT handling.

## Integration Points
This small subtree contributes a single Conexant/Digicolor platform into the ARM DT build matrix via the standard manifest mechanism.

## Risks
The repeated line is the main local issue. Beyond that, one-board subtrees are vulnerable to bit-rot because they get little structural attention.

## Test/Build Signals
A successful configuration-specific build should yield `cx92755_equinox.dtb`. The duplication does not change the output artifact but is visible in source audits.
