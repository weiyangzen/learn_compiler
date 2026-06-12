# Research: sources/linux/arch/mips/boot/dts/mobileye/Makefile

## Purpose
Enumerates DTB outputs for this vendor-specific MIPS device-tree subdirectory.

## Important APIs/Data Structures
- Build declarations: `dtb-$(CONFIG_MACH_EYEQ5) = eyeq5-epm5.dtb`, `dtb-$(CONFIG_MACH_EYEQ6H) = eyeq6h-epm6.dtb`, `dtb-$(CONFIG_MACH_EYEQ6LPLUS) = eyeq6lplus-epm6.dtb`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `dtb-$(CONFIG_MACH_EYEQ5) = eyeq5-epm5.dtb`, `dtb-$(CONFIG_MACH_EYEQ6H) = eyeq6h-epm6.dtb`, `dtb-$(CONFIG_MACH_EYEQ6LPLUS) = eyeq6lplus-epm6.dtb` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `dtb-*` assignments determine which DTB artifacts are emitted.
