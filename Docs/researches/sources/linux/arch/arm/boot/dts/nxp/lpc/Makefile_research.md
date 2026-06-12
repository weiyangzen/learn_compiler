# Research: sources/linux/arch/arm/boot/dts/nxp/lpc/Makefile

## Purpose
This Kbuild fragment enumerates ARM device tree blobs for NXP LPC18xx and LPC32xx platforms. Its job is to tell the DTS build system which board descriptions should be emitted when the corresponding architecture options are enabled.

## Important APIs/Data Structures
The core interface is the `dtb-$(CONFIG_...) += ...` pattern. `CONFIG_ARCH_LPC18XX` and `CONFIG_ARCH_LPC32XX` gate two board lists.

## Control Flow
Kbuild evaluates the config symbols, appends matching `.dtb` targets to the global device-tree build list, and then invokes `dtc` on those sources. There is no procedural logic beyond conditional variable expansion.

## Dependencies
It depends on the named `.dts` files existing in the same subtree and on the matching ARM SoC Kconfig symbols being selectable. The wider dependency chain is the kernel DTS build machinery under `arch/arm/boot/dts`.

## Integration Points
This file is included from higher-level DTS makefiles during ARM `dtbs` builds. Packagers and CI systems indirectly consume its outputs when they build LPC kernels.

## Risks
The file has no validation beyond build resolution, so stale filenames or wrong config guards produce missing or orphaned DTBs. Board coverage is also easy to drift if new LPC DTS files are added elsewhere but not listed here.

## Test/Build Signals
Successful `make ARCH=arm dtbs` with `CONFIG_ARCH_LPC18XX` or `CONFIG_ARCH_LPC32XX` is the main build signal. Runtime confidence comes from booting the listed LPC boards with the generated DTBs.
