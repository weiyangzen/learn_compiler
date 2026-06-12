# Research: sources/linux/arch/mips/include/asm/hw_irq.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
The header surface is almost entirely declarative and compile-time driven.

## Control Flow
This is a pure declaration layer with no executable control flow of its own.

## Dependencies
Direct dependencies are `linux/atomic.h`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 20 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family.
