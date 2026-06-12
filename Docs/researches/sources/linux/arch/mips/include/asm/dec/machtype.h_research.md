# Research: sources/linux/arch/mips/include/asm/dec/machtype.h

## Purpose
Various machine type macros. It acts as a board or SoC contract that platform code uses to describe address maps, interrupt bits, and feature wiring.

## Important APIs/Data Structures
The macro surface is anchored by `TURBOCHANNEL`, `IOASIC`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `TURBOCHANNEL`, `IOASIC`.

## Dependencies
Direct dependencies are `asm/bootinfo.h`.

## Integration Points
DECstation board setup, memory/error handling, and interrupt code are the main consumers.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked.

## Test/Build Signals
The header is 27 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family. Runtime confidence usually depends on platform-specific boot and device initialization succeeding, since many values are hardware-facing.
