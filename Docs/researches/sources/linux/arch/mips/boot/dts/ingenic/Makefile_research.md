# Research: sources/linux/arch/mips/boot/dts/ingenic/Makefile

## Purpose
Enumerates DTB outputs for this vendor-specific MIPS device-tree subdirectory.

## Important APIs/Data Structures
- Build declarations: `dtb-$(CONFIG_JZ4740_QI_LB60) = qi_lb60.dtb`, `dtb-$(CONFIG_JZ4740_RS90) = rs90.dtb`, `dtb-$(CONFIG_JZ4770_GCW0) = gcw0.dtb`, `dtb-$(CONFIG_JZ4780_CI20) = ci20.dtb`, `dtb-$(CONFIG_X1000_CU1000_NEO) = cu1000-neo.dtb`, `dtb-$(CONFIG_X1830_CU1830_NEO) = cu1830-neo.dtb`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `dtb-$(CONFIG_JZ4740_QI_LB60) = qi_lb60.dtb`, `dtb-$(CONFIG_JZ4740_RS90) = rs90.dtb`, `dtb-$(CONFIG_JZ4770_GCW0) = gcw0.dtb`, `dtb-$(CONFIG_JZ4780_CI20) = ci20.dtb`, `dtb-$(CONFIG_X1000_CU1000_NEO) = cu1000-neo.dtb`, `dtb-$(CONFIG_X1830_CU1830_NEO) = cu1830-neo.dtb` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `dtb-*` assignments determine which DTB artifacts are emitted.
