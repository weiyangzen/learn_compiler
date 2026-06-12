# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.lang/concept.arithmetic/signed_integral.cc

## Purpose
Checks the sign-sensitive rules for `std::signed_integral`.

## Important APIs/Data Structures
The core API is `std::signed_integral`, with platform-sensitive probes for `char`, `wchar_t`, `char8_t`, and extended integer types.

## Control Flow
Positive and negative `static_assert`s encode which built-in and user-defined categories count as signed integrals, using `std::is_signed_v` for implementation-defined character signedness.

## Dependencies
It includes `<concepts>` and depends on target macros such as `_GLIBCXX_USE_CHAR8_T` and `__GLIBCXX_TYPE_INT_N_0`.

## Integration Points
This is a low-level semantic check for the signed branch of the arithmetic concepts implementation.

## Risks
Because some character signedness is implementation-defined, the assertions intentionally vary by platform; the duplicated `int&` negative assertion adds no extra coverage.

## Test/Build Signals
All compile-time assertions must hold for the translation unit to pass.
