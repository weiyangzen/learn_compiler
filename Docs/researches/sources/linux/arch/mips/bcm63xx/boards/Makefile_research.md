# Research: sources/linux/arch/mips/bcm63xx/boards/Makefile

## Purpose
Defines how this MIPS platform subtree is built by Kbuild.

## Important APIs/Data Structures
- Build declarations: `obj-$(CONFIG_BOARD_BCM963XX) = board_bcm963xx.o`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `obj-$(CONFIG_BOARD_BCM963XX) = board_bcm963xx.o` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `obj-*` or `hostprogs` assignments determine which objects or tools are built.
