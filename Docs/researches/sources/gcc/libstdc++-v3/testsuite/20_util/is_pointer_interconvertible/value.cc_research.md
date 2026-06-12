# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_pointer_interconvertible/value.cc

## Purpose
This is the main semantic regression test for `is_pointer_interconvertible`. It exercises `std::is_pointer_interconvertible_base_of`, `std::is_pointer_interconvertible_base_of_v` across a matrix of positive and negative cases and uses compile-time assertions to lock in the library's current interpretation of the trait.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_pointer_interconvertible_base_of`, `std::is_pointer_interconvertible_base_of_v`.
- Preprocessor control points: `__cpp_lib_is_pointer_interconvertible`.
- Local types/data carriers under test: `struct B { };`, `struct D : B { int i; };`, `struct E : D { };`, `struct D1 : B { };`.

## Control Flow
Most of the work happens at translation time through 18 `static_assert` checks. Representative assertions include `static_assert( std::is_pointer_interconvertible_base_of<void, void>::value`, `static_assert( std::is_pointer_interconvertible_base_of<B, B>::value`, `static_assert( std::is_pointer_interconvertible_base_of_v<B, B> );`.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++20 } }`.
- Driver/configuration hooks: `// { dg-add-options no_pch }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_pointer_interconvertible`, so its outcome contributes to type-traits conformance coverage for that family.

## Risks
- The assertion matrix is selective, so new language rules or compiler builtins can still regress on uncovered type combinations even if this file keeps passing.

## Test/Build Signals
- `// { dg-do compile { target c++20 } }`
- `// { dg-add-options no_pch }`
- Contains 18 visible `static_assert` checks in the source file.
