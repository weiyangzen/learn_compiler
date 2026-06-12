# Research: sources/linux/arch/mips/include/asm/dec/system.h

## Purpose
Generic DECstation/DECsystem bits. It acts as a board or SoC contract that platform code uses to describe address maps, interrupt bits, and feature wiring.

## Important APIs/Data Structures
The header surface is almost entirely declarative and compile-time driven.

## Control Flow
This is a pure declaration layer with no executable control flow of its own.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types.

## Integration Points
DECstation board setup, memory/error handling, and interrupt code are the main consumers.

## Risks
Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 15 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family. Runtime confidence usually depends on platform-specific boot and device initialization succeeding, since many values are hardware-facing.
