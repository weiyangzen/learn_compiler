# Research: sources/linux/arch/mips/alchemy/common/Makefile

## Purpose
This makefile defines the common Alchemy SoC support objects that are always built when the Alchemy platform subtree is enabled.

## Important APIs/Data Structures
The single important structure is the `obj-y` list:
`prom.o time.o clock.o platform.o power.o gpiolib.o setup.o sleeper.o dma.o dbdma.o vss.o irq.o usb.o`

## Control Flow
There is no runtime flow. Build evaluation appends all of these objects to the Alchemy common support archive in a fixed order.

## Dependencies
It depends on the corresponding source files existing and being valid for the selected SoC and board combinations.

## Integration Points
This is the aggregation point for shared Alchemy platform code. Board files from `arch/mips/alchemy/` depend on services implemented by several of these objects, especially `platform.o`, `gpiolib.o`, `irq.o`, `prom.o`, and `clock.o`.

## Risks
Because everything is unconditional once the directory is selected, dead or obsolete support code can stay linked for long periods. The object list also encodes an implicit maintenance boundary: adding new shared SoC support requires updating this file or the code will never build.

## Test/Build Signals
Any successful Alchemy build should compile the full object list. Missing symbols between common objects are usually visible at link time because this file pulls the whole support set in together.
