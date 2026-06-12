# Research: sources/linux/arch/mips/n64/Makefile

## Purpose
Declares the Nintendo 64 platform objects built for this MIPS subplatform.

## Important APIs/data structures
- `obj-y := init.o irq.o` unconditionally builds the N64 initialization and IRQ support objects.

## Control flow
When the N64 platform directory is included by the parent build, only two object files are compiled and linked: the board setup logic and the IRQ hook.

## Dependencies
Depends on the parent MIPS platform selection to include this directory.

## Integration points
It is the build-level aggregation point for the N64 board support represented in this subset.

## Risks
Minimal, but any future N64 source additions would need explicit listing here or they will never build.

## Test/build signals
The explicit `obj-y` line is the sole build signal. Successful platform builds require both objects to compile.
