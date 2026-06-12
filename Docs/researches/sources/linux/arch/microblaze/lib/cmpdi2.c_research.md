# Research: sources/linux/arch/microblaze/lib/cmpdi2.c

## Purpose
Implements signed 64-bit comparison helper logic for compiler-generated calls.

## Important APIs/Data Structures
Defines `word_type __cmpdi2(long long a, long long b)` and uses `DWunion` from `libgcc.h`.

## Control Flow
The helper compares signed high halves first, then unsigned low halves if the high halves match, and returns libgcc-style ordering codes rather than a direct boolean.

## Dependencies
Depends on `libgcc.h` and exports `__cmpdi2`.

## Integration Points
Used by compiled code that needs helper-based 64-bit comparisons.

## Risks
The non-boolean return convention is easy to misuse if called manually, but correct for compiler-emitted libgcc ABI expectations.

## Test/Build Signals
Build signal is the exported `__cmpdi2` symbol.
