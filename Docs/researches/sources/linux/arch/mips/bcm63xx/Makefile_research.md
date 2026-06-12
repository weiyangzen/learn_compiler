# Research: sources/linux/arch/mips/bcm63xx/Makefile

## Purpose
Defines how this MIPS platform subtree is built by Kbuild.

## Important APIs/Data Structures
- Build declarations: `obj-y = clk.o cpu.o cs.o gpio.o irq.o nvram.o prom.o reset.o \`, `obj-$(CONFIG_EARLY_PRINTK) = early_printk.o`, `obj-y = boards/`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `obj-y = clk.o cpu.o cs.o gpio.o irq.o nvram.o prom.o reset.o \`, `obj-$(CONFIG_EARLY_PRINTK) = early_printk.o`, `obj-y = boards/` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `obj-*` or `hostprogs` assignments determine which objects or tools are built.
