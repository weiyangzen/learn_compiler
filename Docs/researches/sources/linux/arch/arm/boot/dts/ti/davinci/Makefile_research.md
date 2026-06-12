# Research: sources/linux/arch/arm/boot/dts/ti/davinci/Makefile

## Purpose
This makefile declares DaVinci DTB targets for the ARM DTS build. It captures the small supported set of DA850-based boards.

## Important APIs/Data Structures
The file uses `dtb-$(CONFIG_ARCH_DAVINCI) += ...` with four board DTBs. The list itself is the operative data.

## Control Flow
If `CONFIG_ARCH_DAVINCI` is enabled, Kbuild builds the listed board DTBs. No overlays or custom flags are defined here.

## Dependencies
It depends on the DA850 DTS sources and the DaVinci architecture config symbol. Shared TI includes used by those DTS files are transitive dependencies.

## Integration Points
This file is reached through the parent TI makefile and plugs DaVinci boards into the ARM DTB artifact set. It is the clear update point for DaVinci board DTS support.

## Risks
The small list is simple, but stale manifest entries or forgotten new boards are still possible. Because DaVinci is an older family, regular runtime testing may be limited.

## Test/Build Signals
Successful DTB compilation with `CONFIG_ARCH_DAVINCI=y` is the direct signal. Runtime validation requires booting at least one DA850 board from the list.
