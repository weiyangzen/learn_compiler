# Research: sources/linux/arch/microblaze/lib/udivsi3.S

## Purpose
Implements unsigned 32-bit division in MicroBlaze assembly.

## Important APIs/Data Structures
Defines `__udivsi3`, using temporary registers to track quotient, remainder, and loop count.

## Control Flow
The routine handles trivial equality and ordering cases early, then performs a 32-step shift/subtract division loop. It keeps the remainder in `r30`, accumulates quotient bits in `r3`, and returns zero on divide-by-zero or zero-dividend cases.

## Dependencies
Depends on MicroBlaze ABI and assembler linkage.

## Integration Points
Used by compiler-generated unsigned division and exported through the architecture symbol set.

## Risks
Division-by-zero behavior is defined here as returning zero. The early signed-looking branch cases are implementing unsigned comparisons through bit tests and need careful maintenance.

## Test/Build Signals
Build signal is its inclusion in `obj-y` and later export.
