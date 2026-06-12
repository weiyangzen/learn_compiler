# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_drsub.c

## Purpose
Implements double reversed subtraction helper in C.

## Important APIs/Data Structures
Exports `__aeabi_drsub(fp_t a, fp_t b)` and declares `__aeabi_dsub`.

## Control Flow
Returns `__aeabi_dsub(b, a)`, reversing operands exactly.

## Dependencies
Defines `DOUBLE_PRECISION` and includes `../fp_lib.h`.

## Integration Points
ARM EABI symbol for `b - a` used when the compiler selects reversed subtraction.

## Risks
Semantics depend entirely on `__aeabi_dsub`, including NaN and signed-zero behavior.

## Test/Build Signals
Compare against direct subtraction with operands reversed for representative double values.
