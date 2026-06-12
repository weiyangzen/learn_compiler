# Research: sources/linux/arch/mips/include/asm/ip32/ip32_ints.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It acts as a board or SoC contract that platform code uses to describe address maps, interrupt bits, and feature wiring.

## Important APIs/Data Structures
Notable enums include `enum ip32_irq_no`.

## Control Flow
This is a pure declaration layer with no executable control flow of its own.

## Dependencies
Direct dependencies are `asm/irq.h`.

## Integration Points
SGI IP32 platform code uses these constants to program CRIME/MACE blocks and route interrupts.

## Risks
The main risk is contract drift between this header and the code that assumes its constants or layouts.

## Test/Build Signals
The header is 114 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family. Runtime confidence usually depends on platform-specific boot and device initialization succeeding, since many values are hardware-facing.
