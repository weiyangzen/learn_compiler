# Research: sources/linux/arch/microblaze/lib/mulsi3.S

## Purpose
Implements signed 32-bit multiplication in MicroBlaze assembly.

## Important APIs/Data Structures
Defines `__mulsi3`, returning the product in `r3`.

## Control Flow
The routine checks for zero operands, records the sign of the result, converts operands to positive when needed, then performs a shift/add multiply loop driven by the multiplier bits. It negates the result at the end if the original operand signs differed.

## Dependencies
Depends on the MicroBlaze ABI and basic instruction set only.

## Integration Points
Used for compiler-generated signed multiplication operations and exported to modules.

## Risks
The routine is straightforward but must handle sign normalization and carry behavior consistently across all operand combinations.

## Test/Build Signals
Build signal is inclusion in the architecture lib objects and export via `microblaze_ksyms.c`.
