# Research: sources/linux/arch/arm/mach-rockchip/Makefile

## Purpose
Declares which Rockchip ARM machine objects are built for base, suspend, and SMP configurations.

## Important APIs/Data Structures
- `obj-$(CONFIG_ARCH_ROCKCHIP) += rockchip.o`
- `obj-$(CONFIG_PM_SLEEP) += pm.o sleep.o`
- `obj-$(CONFIG_SMP) += headsmp.o platsmp.o`
- `CFLAGS_platsmp.o := -march=armv7-a` forces the SMP file to build with ARMv7 instructions.

## Control Flow
No runtime logic. The file partitions the directory into always-on DT machine support, optional suspend support, and optional SMP support.

## Dependencies
Depends on Kbuild, `CONFIG_ARCH_ROCKCHIP`, `CONFIG_PM_SLEEP`, and `CONFIG_SMP`.

## Integration Points
This is the build contract that ties the Kconfig symbol to the individual Rockchip machine-support implementation files.

## Risks
The explicit `-march=armv7-a` on `platsmp.o` is important; removing or changing it could silently break the instructions used in the SMP path.

## Test/Build Signals
Verification is straightforward: the expected object set should appear or disappear with the corresponding config toggles.
