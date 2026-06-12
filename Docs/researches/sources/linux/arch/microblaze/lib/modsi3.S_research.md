# Research: sources/linux/arch/microblaze/lib/modsi3.S

## Purpose
Implements signed 32-bit modulo in MicroBlaze assembly.

## Important APIs/Data Structures
Defines `__modsi3`, using the same shift/subtract division structure as `__divsi3` but returning the remainder in `r3`.

## Control Flow
The routine normalizes signs, runs the long-division loop to track quotient and remainder, then conditionally negates the remainder according to the dividend sign before returning. Zero/divide-by-zero cases return zero.

## Dependencies
Depends on MicroBlaze ABI and assembler linkage.

## Integration Points
Used for compiler-generated signed modulo operations and exported from the architecture symbol table.

## Risks
Modulo sign rules are subtle; a mismatch with compiler expectations would show up in signed arithmetic edge cases.

## Test/Build Signals
Build signal is inclusion in `obj-y` and export through `microblaze_ksyms.c`.
