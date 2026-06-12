# Research: sources/linux/arch/mips/boot/dts/img/Makefile

## Purpose
Enumerates DTB outputs for this vendor-specific MIPS device-tree subdirectory.

## Important APIs/Data Structures
- Build declarations: `dtb-$(CONFIG_FIT_IMAGE_FDT_BOSTON) = boston.dtb`, `dtb-$(CONFIG_FIT_IMAGE_FDT_MARDUK) = pistachio_marduk.dtb`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `dtb-$(CONFIG_FIT_IMAGE_FDT_BOSTON) = boston.dtb`, `dtb-$(CONFIG_FIT_IMAGE_FDT_MARDUK) = pistachio_marduk.dtb` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `dtb-*` assignments determine which DTB artifacts are emitted.
