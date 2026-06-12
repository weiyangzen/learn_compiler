# Research: sources/linux/arch/arm/boot/dts/realtek/Makefile

## Purpose
This makefile lists the Realtek ARM DTBs built for `CONFIG_ARCH_REALTEK`. It is a minimal manifest for the supported RTD1195 boards in this subtree.

## Important APIs/Data Structures
The file uses one `dtb-$(CONFIG_ARCH_REALTEK) += ...` assignment containing two board DTBs. There are no overlays, flags, or subdirectory recursions.

## Control Flow
Kbuild either includes both DTB targets when `CONFIG_ARCH_REALTEK` is enabled or ignores the file’s targets entirely when it is not. The rest of the build path is standard DTB compilation.

## Dependencies
It depends on the RTD1195 DTS sources and the Realtek ARM Kconfig symbol. Any shared `dtsi` includes those board files require are outside this file but transitively necessary.

## Integration Points
This makefile plugs into the top-level ARM DTS build and effectively advertises the supported Realtek set for this architecture slice. Distribution builds consume it indirectly when generating DTB packages.

## Risks
With only two targets, the main risk is neglect: new DTS files may never be built if this manifest is not updated. Minimal board count also means CI can easily miss platform-specific regressions if the Realtek config is seldom exercised.

## Test/Build Signals
Successful `dtbs` generation with `CONFIG_ARCH_REALTEK=y` is the build signal. Board boot testing on both listed RTD1195 machines is the meaningful runtime signal.
