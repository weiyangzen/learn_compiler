# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_layout_compatible/is_corresponding_member.cc

## Purpose
This compile-time test validates `std::is_corresponding_member` with inherited members whose apparent names are shared through different member-pointer types. It demonstrates that the algorithm depends on the pointer-to-member types, not just the selected subobjects.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_corresponding_member`.
- Local types/data carriers under test: `struct A { int a; };`, `struct B { int b; };`, `struct C: public A, public B { }; // not a standard-layout class`.

## Control Flow
Most of the work happens at translation time through 3 `static_assert` checks. Representative assertions include `static_assert( is_corresponding_member( &C::a, &C::b ) );`, `static_assert( ! is_corresponding_member( a, b ) );`, `static_assert( noexcept(!is_corresponding_member(a, b)) );`.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++20 } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_layout_compatible`, so its outcome contributes to type-traits conformance coverage for that family.
- The file also acts as a standard-version integration gate, because it only participates when the compiler advertises the relevant C++20, C++23, or C++26 surface area.

## Risks
- The main risk is semantic drift between evolving language rules and the fixed expectations embedded in this file.

## Test/Build Signals
- `// { dg-do compile { target c++20 } }`
- Contains 3 visible `static_assert` checks in the source file.
