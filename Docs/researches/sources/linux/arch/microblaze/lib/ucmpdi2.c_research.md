# Research: sources/linux/arch/microblaze/lib/ucmpdi2.c

## Purpose
Implements unsigned 64-bit comparison helper logic.

## Important APIs/Data Structures
Defines `word_type __ucmpdi2(unsigned long long a, unsigned long long b)` using `DWunion`.

## Control Flow
The helper compares unsigned high words first, then unsigned low words, and returns libgcc-style less/equal/greater codes.

## Dependencies
Depends on `libgcc.h` and exports `__ucmpdi2`.

## Integration Points
Used by compiler-generated unsigned 64-bit comparisons.

## Risks
As with `__cmpdi2`, the non-boolean return convention matters; callers are expected to be compiler-generated.

## Test/Build Signals
Build signal is the exported helper symbol.
