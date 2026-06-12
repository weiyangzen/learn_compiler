# Research: sources/linux/arch/arm/boot/dts/amlogic/Makefile

## Purpose
Defines the legacy Meson8/Meson8b/Meson8m2 DTBs built for this Amlogic ARM subtree.

## Important APIs/Data Structures
Uses one `dtb-$(CONFIG_MACH_MESON8)` aggregation containing six board DTB filenames spanning several closely related Meson8-era variants.

## Control Flow
The target list is enabled as a batch when `CONFIG_MACH_MESON8` is selected. Kbuild then feeds each listed source through DTC using the common ARM rules.

## Dependencies
Depends on the board `.dts` sources and on the legacy Meson machine-family Kconfig symbol remaining the switch that governs them.

## Integration Points
This makefile ties older Amlogic board coverage into the ARM DTB build without introducing separate per-SoC subdirectories. It is effectively the vendor manifest for these pre-GX/SM series boards.

## Risks
The narrow config gating means boards disappear from builds if the controlling Kconfig symbol changes or is retired. As a plain name list, stale filenames are the dominant failure mode.

## Test/Build Signals
When `CONFIG_MACH_MESON8=y`, `make dtbs` should produce the six listed `meson8*` outputs. Missing outputs or DTC errors indicate either source problems or name drift in this manifest.
