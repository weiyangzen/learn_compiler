# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_dcmp.S

## Purpose
Defines ARM EABI double comparison predicate wrappers returning integer booleans.

## Important APIs/Data Structures
Macro `DEFINE_AEABI_DCMP` generates `__aeabi_dcmpeq`, `__aeabi_dcmplt`, `__aeabi_dcmple`, `__aeabi_dcmpge`, and `__aeabi_dcmpgt`.

## Control Flow
Each wrapper calls the corresponding libgcc-style double comparison helper, compares the result with zero, and returns 1 or 0 for the requested predicate.

## Dependencies
Includes `../assembly.h` and depends on `__eqdf2`, `__ltdf2`, `__ledf2`, `__gedf2`, and `__gtdf2`-style helpers.

## Integration Points
ARM RTABI predicate symbols used by generated code and by conditional compare routines.

## Risks
NaN semantics are inherited from the underlying helper selected for each predicate.

## Test/Build Signals
Predicate truth tables for finite, equal, signed zero, infinity, and NaN operands.
