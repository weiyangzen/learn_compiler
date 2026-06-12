# Research: sources/linux/drivers/net/ethernet/wangxun/Makefile

## Purpose
This Makefile routes enabled Wangxun Kconfig symbols to their driver subdirectories.

## Important APIs/Data Structures
The file uses kbuild directory object rules: `obj-$(CONFIG_LIBWX) += libwx/`, `obj-$(CONFIG_TXGBE) += txgbe/`, `obj-$(CONFIG_TXGBEVF) += txgbevf/`, `obj-$(CONFIG_NGBE) += ngbe/`, and `obj-$(CONFIG_NGBEVF) += ngbevf/`.

## Control Flow
There is no runtime control flow. During kbuild, enabled or modular symbols decide which subdirectory Makefiles are descended into.

## Dependencies
The Makefile depends on symbols declared in the adjacent Kconfig. The actual source dependencies are delegated to the selected subdirectories, with `libwx/` selected whenever `CONFIG_LIBWX` is set by a Wangxun driver.

## Integration Points
This file integrates Wangxun's shared library and PF/VF driver directories into the kernel Ethernet build. It ensures `libwx` participates whenever selected and that each driver family is built from its own subdirectory.

## Risks
Ordering is important if downstream objects depend on `libwx`; this Makefile lists `libwx/` first, matching that expectation. Renaming a driver directory or symbol without updating this file would disconnect that driver from the build.

## Test/Build Signals
Enable each Wangxun Kconfig symbol and confirm kbuild enters the matching subdirectory. Combined builds should show `libwx/` plus the selected PF/VF directories, while disabling all driver symbols should omit this directory's objects.
