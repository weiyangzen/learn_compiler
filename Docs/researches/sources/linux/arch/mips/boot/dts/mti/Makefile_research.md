# Research: sources/linux/arch/mips/boot/dts/mti/Makefile

## Purpose
Enumerates DTB outputs for this vendor-specific MIPS device-tree subdirectory.

## Important APIs/Data Structures
- Build declarations: `dtb-$(CONFIG_MIPS_MALTA) = malta.dtb`, `dtb-$(CONFIG_LEGACY_BOARD_SEAD3) = sead3.dtb`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `dtb-$(CONFIG_MIPS_MALTA) = malta.dtb`, `dtb-$(CONFIG_LEGACY_BOARD_SEAD3) = sead3.dtb` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `dtb-*` assignments determine which DTB artifacts are emitted.
