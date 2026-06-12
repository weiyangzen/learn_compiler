# Research: sources/linux/arch/mips/boot/dts/Makefile

## Purpose
Enumerates DTB outputs for this vendor-specific MIPS device-tree subdirectory.

## Important APIs/Data Structures
- This file exposes most of its value through its presence in the build or through tiny shim logic rather than a wide local API surface.

## Control Flow
Control flow is build-time only through Kbuild variable assignments.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `dtb-*` assignments determine which DTB artifacts are emitted.
