# Research: sources/linux/arch/arm/mach-rpc/Makefile

## Purpose
Lists the machine-local objects needed for Acorn RiscPC support.

## Important APIs/Data Structures
- The directory always builds `dma.o`, `ecard.o`, `ecard-loader.o`, `fiq.o`, `floppydma.o`, `io-acorn.o`, `irq.o`, `riscpc.o`, and `time.o`.

## Control Flow
There is no runtime logic. The Makefile expresses that the RiscPC slice is composed of DMA, expansion-card, FIQ, IRQ, machine, and timer support pieces.

## Dependencies
Depends on Kbuild and the parent architecture selecting this directory.

## Integration Points
This file is the build glue joining all RPC support units into one machine-support bundle.

## Risks
Because everything is unconditional inside the directory, partial feature removal is not expressed here; maintenance has to happen inside the source files themselves.

## Test/Build Signals
A correct build should produce all nine objects whenever `mach-rpc` is entered.
