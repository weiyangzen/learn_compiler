# Research: sources/linux/drivers/media/platform/sunxi/Makefile

## Purpose
This Makefile descends into all Sunxi media platform driver subdirectories. It is a directory aggregator and does not directly compile source files.

## Important APIs/Data Structures
The only build interface is Kbuild `obj-y += <dir>/`, which tells Kbuild to visit each directory unconditionally.

## Control Flow
When the parent media platform Makefile reaches `sunxi/`, Kbuild evaluates this file and then evaluates the Kbuild files in all listed subdirectories. Actual object selection is controlled by each subdirectory's `obj-$(CONFIG_...)` line.

## Dependencies
It depends on the presence of the listed subdirectories: `sun4i-csi`, `sun6i-csi`, `sun6i-mipi-csi2`, `sun8i-a83t-mipi-csi2`, `sun8i-di`, and `sun8i-rotate`.

## Integration Points
This file pairs with `sources/linux/drivers/media/platform/sunxi/Kconfig`, which exposes the selectable symbols. The parent media platform build includes this directory; this file fans out to the Sunxi driver families.

## Risks
A stale directory entry causes build-system errors even if the matching config option is disabled, because `obj-y` still visits the directory. Missing a new driver directory prevents its local Makefile from participating.

## Test/Build Signals
Signals are Kbuild successfully entering every child directory and compiling only objects selected by the child configuration symbols. `make M=drivers/media/platform/sunxi` style builds should parse each listed subdirectory.
