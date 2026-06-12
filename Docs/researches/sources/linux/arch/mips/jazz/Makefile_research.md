# Research: sources/linux/arch/mips/jazz/Makefile

## Purpose
Build manifest for the Jazz platform code, ensuring that IRQ, DMA, reset, and setup support always enter the kernel when Jazz machine support is enabled.

## Important APIs/Data Structures
The meaningful interface is the `obj-y := irq.o jazzdma.o reset.o setup.o` object list, which defines the Jazz platform's mandatory compilation units.

## Control Flow
Kbuild evaluates this file when the Jazz platform directory is entered and unconditionally adds the four board-support objects into the built-in MIPS kernel image.

## Dependencies
Depends on Kbuild and on Kconfig selecting the Jazz platform directory. It couples directly to the source files named in the object list.

## Integration Points
Integrated into the architecture build graph so board selection in Kconfig materializes as linked low-level platform support in the final kernel image.

## Risks
This file is simple, but object-list drift can omit critical platform initialization or accidentally pull in stale code. Because these are built-in objects, link order can also matter for initcall registration.

## Test/Build Signals
Primary signal is the presence of the expected Jazz objects in build logs and linked images. There is no runtime logic here beyond whether the required objects were compiled in.
