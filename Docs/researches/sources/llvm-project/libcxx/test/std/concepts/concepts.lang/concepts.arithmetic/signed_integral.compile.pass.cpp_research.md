# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.lang/concepts.arithmetic/signed_integral.compile.pass.cpp

## Purpose
This compile-only test validates `std::signed_integral<T>` for standard signed integers, optional signed 128-bit integers, and implementation-defined character signedness, while rejecting unsigned and non-integral types.

## Important APIs/Data Structures
The main API is `std::signed_integral`. `CheckSignedIntegralQualifiers<T>()` verifies cv propagation and rejects references, pointers, and function forms. It uses `std::is_signed_v` to express platform-dependent expectations for `wchar_t`, `bool`, `char`, `char8_t`, `char16_t`, and `char32_t`.

## Control Flow
All checks are `static_assert`s. The file separates standard signed types, character/bool conditional signedness, unsigned negatives, optional 128-bit integers, non-integral negatives, and shared subsumption checks.

## Dependencies
It includes `<concepts>`, `<type_traits>`, `"arithmetic.h"`, and `"test_macros.h"`. `TEST_HAS_NO_INT128` guards extended integer checks.

## Integration Points
This test confirms that `signed_integral` refines `integral` and that overload resolution through `CheckSubsumption` chooses the signed-specific overload.

## Risks
Platform-dependent signedness can make hard-coded expectations wrong, so the test correctly delegates those cases to `std::is_signed_v`. Incorrect constraint subsumption may compile simple concept checks but fail the overload checks.

## Test/Build Signals
Passing means all compile-time assertions hold. Failures identify either classification mismatch or broken signed/unsigned concept refinement.
