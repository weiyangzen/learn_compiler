# Research: sources/linux/arch/arm/boot/dts/samsung/Makefile

## Purpose
This makefile lists Samsung ARM DTBs across Exynos3/4/5, S3C64XX, and S5PV210 families. It is the build manifest for Samsung board device trees in the 32-bit ARM tree.

## Important APIs/Data Structures
The file uses several `dtb-$(CONFIG_...) += ...` groups, one per Samsung architecture family. The group boundaries are meaningful because they map directly to separate Kconfig selections and pinctrl binding headers.

## Control Flow
Kbuild evaluates each Samsung config symbol independently and appends the associated board targets. That allows one kernel configuration to build only the DTBs relevant to the enabled Exynos or S3C/S5P family.

## Dependencies
It depends on the listed DTS files, the Samsung ARM architecture options, and shared SoC include files. The associated board descriptions often include family-specific pinctrl headers such as `exynos-pinctrl.h` or `s5pv210-pinctrl.h`.

## Integration Points
This file integrates with ARM DTB packaging, Samsung board maintenance, and CI coverage for device tree compilation. It also acts as a concise upstream support index for Samsung ARM boards.

## Risks
Because support is split by several config symbols, boards can disappear from builds if guards are changed incorrectly. Large grouped lists also make it easy to miss new board files or leave dead targets behind.

## Test/Build Signals
Per-family `dtbs` builds with the relevant Samsung configs enabled are the immediate signal. Hardware boot tests should sample each family, since a successful compile does not validate clocks, regulators, or pinctrl routing.
