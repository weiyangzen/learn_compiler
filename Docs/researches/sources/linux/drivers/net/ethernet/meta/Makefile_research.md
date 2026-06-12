# Research: sources/linux/drivers/net/ethernet/meta/Makefile

## Purpose
This Makefile connects the Meta Ethernet vendor directory to the kernel build system and conditionally descends into the `fbnic/` driver directory.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_FBNIC) += fbnic/`, which makes the subdirectory part of the build when `CONFIG_FBNIC` is enabled as built-in or module.

## Control Flow
Kbuild expands `obj-y` or `obj-m` based on `CONFIG_FBNIC`. If the symbol is disabled, no Meta driver objects are visited from this directory.

## Dependencies
It depends on `CONFIG_FBNIC` being defined by `meta/Kconfig` and on the `fbnic/Makefile` providing the actual object list.

## Integration Points
The parent Ethernet Makefile includes this vendor directory when vendor support is enabled. This file then delegates all driver object selection to `sources/linux/drivers/net/ethernet/meta/fbnic/Makefile`.

## Risks
The directory rule must stay synchronized with the Kconfig symbol and folder name. Adding more Meta drivers would require additional conditional subdirectory or object entries.

## Test/Build Signals
Build signals are straightforward: with `CONFIG_FBNIC=n`, the directory is skipped; with `CONFIG_FBNIC=y` or `m`, Kbuild enters `fbnic/` and builds the driver according to the sub-Makefile.
