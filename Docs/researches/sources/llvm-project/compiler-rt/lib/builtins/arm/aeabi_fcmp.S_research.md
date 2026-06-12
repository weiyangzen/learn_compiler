# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_fcmp.S

## Purpose
Defines ARM EABI single-precision comparison predicate wrappers returning integer booleans.

## Important APIs/Data Structures
Macro `DEFINE_AEABI_FCMP` generates `__aeabi_fcmpeq`, `__aeabi_fcmplt`, `__aeabi_fcmple`, `__aeabi_fcmpge`, and `__aeabi_fcmpgt`.

## Control Flow
Calls the corresponding single-precision comparison helper, tests its return value, and normalizes the predicate result to 0 or 1.

## Dependencies
Includes `../assembly.h`; depends on soft-float comparison helpers such as `__eqsf2`, `__ltsf2`, and `__lesf2`.

## Integration Points
Used by ARM EABI code generation and by flag-returning compare helpers.

## Risks
Underlying helper choice controls unordered behavior, so predicate mapping must remain exact.

## Test/Build Signals
Validate all predicates across less/equal/greater/unordered inputs.
