# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_cdcmpeq_check_nan.c

## Purpose
Provides the C NaN predicate used by `__aeabi_cdcmpeq`.

## Important APIs/Data Structures
Uses `du_int`/integer bit tests from `int_lib.h` and `<stdint.h>` to inspect double encodings.

## Control Flow
Reinterprets or assembles the double arguments, checks whether either exponent/fraction pattern is NaN, and returns a boolean-like indicator to assembly.

## Dependencies
Includes `../int_lib.h` and `<stdint.h>`.

## Integration Points
Called by ARM assembly comparison routines before flag-setting comparisons.

## Risks
Endianness and ABI argument layout must match the assembly caller.

## Test/Build Signals
NaN/non-NaN double patterns, including signaling and quiet NaNs, are the important cases.
