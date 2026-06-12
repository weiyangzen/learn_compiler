# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.compare/concept.equalitycomparable/equality_comparable_with.compile.pass.cpp

## Purpose
This compile test validates `std::equality_comparable_with<T, U>` across heterogeneous fundamental, pointer, function, member-pointer, standard-library, and custom comparison pairs.

## Important APIs/Data Structures
The main API is `std::equality_comparable_with`. Helper `check_equality_comparable_with<T,U>()` verifies the concept in both directions and across cv-qualified reference forms. The file uses `compare_types.h`, many standard containers, `std::optional`, `std::unique_ptr`, and custom move-only/nonmovable comparison types.

## Control Flow
The file is entirely compile-time. Static assertions enumerate positive and negative heterogeneous comparison pairs, including pointer/nullptr compatibility, arrays with standard-version gating, member function pointer cv/ref/noexcept combinations, standard containers, and custom comparison types with common-reference constraints.

## Dependencies
Includes are `<concepts>`, standard containers, `<optional>`, `<vector>`, `test_macros.h`, and `compare_types.h`. It is unsupported before C++20.

## Integration Points
The test targets the heterogeneous comparison concept that underpins constrained algorithms and comparison customization in libc++.

## Risks
This file is sensitive to common-reference rules, rewritten equality operators, standard-version array changes, and compiler-specific issues noted by the Clang TODO. A concept may pass homogeneous checks but fail these cross-type requirements.

## Test/Build Signals
Passing requires every `static_assert` in the heterogeneous matrix to evaluate as expected.
