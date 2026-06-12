# Research: sources/linux/drivers/media/platform/sunxi/Kconfig

## Purpose
This Kconfig file is the menu entry point for Sunxi media platform drivers. It does not define a selectable symbol itself; it groups the Allwinner media drivers and includes each subdriver Kconfig.

## Important APIs/Data Structures
The important Kconfig construct is `source`, which pulls in submenus for `sun4i-csi`, `sun6i-csi`, `sun6i-mipi-csi2`, `sun8i-a83t-mipi-csi2`, `sun8i-di`, and `sun8i-rotate`.

## Control Flow
During kernel configuration, reaching the Sunxi platform media menu causes Kconfig to evaluate each sourced child file in order. User-visible symbols and dependency checks are defined in those child files.

## Dependencies
This file depends on the relative Linux Kconfig layout under `drivers/media/platform/sunxi/`. Its included files bring in dependencies on V4L2 platform drivers, media controller support, clocks, resets, DMA, PHYs, and runtime PM as appropriate.

## Integration Points
It integrates Sunxi media drivers into the parent media platform Kconfig tree. The corresponding `Makefile` always descends into each child directory, while each child directory decides whether an object is built from its own config symbol.

## Risks
Renaming or moving a child directory without updating this file breaks configuration discovery. The file has no fallback or conditional source logic, so missing child Kconfig files are configuration-time errors.

## Test/Build Signals
Useful signals are successful `oldconfig` or `menuconfig` parsing and visibility of all six Sunxi driver options. Build coverage depends on enabling the child symbols, especially under `COMPILE_TEST`.
