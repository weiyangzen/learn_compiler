# Research: sources/linux/arch/mips/bmips/Makefile

## Purpose
Defines how this MIPS platform subtree is built by Kbuild.

## Important APIs/Data Structures
- Build declarations: `obj-y = setup.o irq.o dma.o`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `obj-y = setup.o irq.o dma.o` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `obj-*` or `hostprogs` assignments determine which objects or tools are built.
