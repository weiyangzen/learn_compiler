# Research: sources/linux/arch/arm/boot/dts/mediatek/Makefile

## Purpose
Lists the ARM DTB targets for several MediaTek mobile, tablet, router, and evaluation-board platforms.

## Important APIs/Data Structures
The core data structure is `dtb-$(CONFIG_ARCH_MEDIATEK)`, which names boards across MT2701, MT65xx, MT76xx, MT81xx, and similar families.

## Control Flow
All listed MediaTek DTBs are enabled under the single `CONFIG_ARCH_MEDIATEK` gate and compiled through the generic ARM DT rules.

## Dependencies
Depends on the listed board DTS sources and on common ARM Kbuild/DTC handling. Related pinmux bindings for at least some boards live in headers such as `mt2701-pinfunc.h` in the same subtree.

## Integration Points
This makefile is the MediaTek build manifest that turns one architecture selection into a broad board-output set. It complements MediaTek pin-function headers that DTS files include to configure pins symbolically.

## Risks
A single broad gate makes the file convenient but can hide per-SoC maintenance gaps. If a pin binding header or DTS filename changes without updating this list, specific boards fall out of build coverage silently.

## Test/Build Signals
Expected outputs are the listed `mt*` DTBs when `CONFIG_ARCH_MEDIATEK=y`. DTC failures often surface downstream include or pinctrl issues because the makefile itself is just a target list.
