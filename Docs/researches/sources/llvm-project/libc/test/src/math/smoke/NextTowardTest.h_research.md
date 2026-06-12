# Research: sources/llvm-project/libc/test/src/math/smoke/NextTowardTest.h

## Purpose
Defines shared tests for `nexttoward` variants, where the direction argument can have wider precision than the return type.

## Important APIs/Data Structures
`NextTowardTestTemplate<T>` is a `FEnvSafeTest` fixture that uses `FPBits`, `Sign`, and a function pointer taking an input `T` plus a long-double-like direction argument.

## Control Flow
The helper tests NaN behavior and boundary stepping from zeros, subnormals, finite extrema, and infinities toward selected direction values.

## Dependencies
Uses `cpp::bit`, `FEnvImpl`, `FPBits`, fenv macros, `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete `nexttoward*` smoke tests include this header to exercise the same directional edge cases for each return type.

## Risks
Mixed-precision comparison can choose the wrong direction if the target value is rounded too early; exception behavior at underflow/overflow boundaries is also sensitive.

## Test/Build Signals
Passing tests show exact neighbor selection and correct fenv behavior when moving toward wider-precision targets.
