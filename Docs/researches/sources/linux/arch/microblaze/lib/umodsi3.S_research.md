# Research: sources/linux/arch/microblaze/lib/umodsi3.S

## Purpose
Implements unsigned 32-bit modulo in MicroBlaze assembly.

## Important APIs/Data Structures
Defines `__umodsi3`, closely related to `__udivsi3` but returning remainder.

## Control Flow
The function handles equality and trivial greater-than cases up front, then performs the same shift/subtract long-division loop while preserving the running remainder in `r3`. Divide-by-zero and zero-dividend cases return zero.

## Dependencies
Depends on MicroBlaze ABI and assembler linkage.

## Integration Points
Used by compiler-generated unsigned modulo operations and exported through the architecture symbol set.

## Risks
As with the division helper, correctness relies on subtle unsigned comparison setup and remainder tracking in hand-written assembly.

## Test/Build Signals
Build signal is inclusion in the architecture lib object list and export path.
