# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_pointer_interconvertible/with_class.cc

## Purpose
This compile-time test covers `std::is_pointer_interconvertible_with_class` on members drawn from standard-layout and non-standard-layout classes. It focuses on the member-pointer classification rules that sit next to the base-of trait tested elsewhere in the same folder.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_pointer_interconvertible_with_class`.
- Local types/data carriers under test: `struct A { int i; long l; };`, `struct B { const int i; };`, `struct C { int f(); };`, `struct D : A { };`.

## Control Flow
Most of the work happens at translation time through 10 `static_assert` checks. Representative assertions include `static_assert( std::is_pointer_interconvertible_with_class(&A::i) );`, `static_assert( ! std::is_pointer_interconvertible_with_class(&A::l) );`, `static_assert( ! std::is_pointer_interconvertible_with_class(a) );`.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++20 } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_pointer_interconvertible`, so its outcome contributes to type-traits conformance coverage for that family.
- The file also acts as a standard-version integration gate, because it only participates when the compiler advertises the relevant C++20, C++23, or C++26 surface area.

## Risks
- The main risk is semantic drift between evolving language rules and the fixed expectations embedded in this file.

## Test/Build Signals
- `// { dg-do compile { target c++20 } }`
- Contains 10 visible `static_assert` checks in the source file.
