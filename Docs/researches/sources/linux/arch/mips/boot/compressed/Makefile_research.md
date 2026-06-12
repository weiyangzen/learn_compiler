# Research: sources/linux/arch/mips/boot/compressed/Makefile

## Purpose
Build manifest for the compressed-kernel support objects and host helpers in this directory.

## Important APIs/Data Structures
- Build declarations: `hostprogs = calc_vmlinuz_load_addr`, `hostprogs = ../elf2ecoff`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `hostprogs = calc_vmlinuz_load_addr`, `hostprogs = ../elf2ecoff` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `obj-*` or `hostprogs` assignments determine which objects or tools are built.
