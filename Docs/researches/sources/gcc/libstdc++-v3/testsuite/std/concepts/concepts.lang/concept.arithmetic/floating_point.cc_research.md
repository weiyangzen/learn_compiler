# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.lang/concept.arithmetic/floating_point.cc

## Purpose
Asserts the membership rules for `std::floating_point` across built-in arithmetic types and several non-arithmetic categories.

## Important APIs/Data Structures
The tested surface is `std::floating_point`, including optional `__float128` support when `_GLIBCXX_USE_FLOAT128` is enabled.

## Control Flow
A set of `static_assert`s marks accepted floating types and rejected integers, pointers, references, arrays, functions, enums, structs, and unions.

## Dependencies
It only includes `<concepts>` and relies on target macros such as `_GLIBCXX_USE_FLOAT128` and `__GLIBCXX_TYPE_INT_N_0` when present.

## Integration Points
This is a direct concept-definition check for the arithmetic portion of libstdc++'s `<concepts>` implementation.

## Risks
Platform-dependent macro branches mean some coverage only exists on targets exposing those extended types.

## Test/Build Signals
The test passes if the file compiles and every `static_assert` remains true.
