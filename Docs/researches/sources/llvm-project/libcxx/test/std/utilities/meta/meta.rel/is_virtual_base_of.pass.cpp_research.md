# Research: sources/llvm-project/libcxx/test/std/utilities/meta/meta.rel/is_virtual_base_of.pass.cpp

## Purpose
C++26 test for `std::is_virtual_base_of`, including private/protected inheritance and ambiguous mixed virtual/non-virtual bases.

## Important APIs/Data Structures
- standard APIs under test: `is_base_of_v`, `is_same_v`, `is_virtual_base_of`, `is_virtual_base_of_v`
- local fixtures/data structures: `Base`, `CrazyDerived`, `CrazyDerivedVirtual`, `Derived`, `Derived2`, `Derived2a`, `Derived2b`, `Derived3Virtual`, `DerivedPrivate`, `DerivedPrivatePrivate`, `DerivedPrivateProtected`, `DerivedProtected`, `DerivedProtectedPrivate`, `DerivedProtectedProtected`, plus 6 more
- local helper functions: `main`, `test`
- compile-time assertions: `11` `static_assert` occurrence(s)

## Control Flow
A `test` helper compares expected values with `std::is_virtual_base_of` and `_v`; fixture hierarchies encode direct, indirect, virtual, non-virtual, private, and ambiguous inheritance.

## Dependencies
- headers: `type_traits`, `cassert`, `test_macros.h`
- lit annotations: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20, c++23; UNSUPPORTED: apple-clang-17
- test harness helpers: `Check`, `test_macros`

## Integration Points
- Runs as a libc++ lit test under `libcxx/test/std/utilities/meta`, mapping directly to the C++ standard type-traits subclauses.
- The `.pass` suffix means the file is compiled and, when it has `main`, executed by the test suite.
- Uses libc++ `test_macros.h` for portable assertions, standard-version gates, diagnostics, and vendor feature handling.

## Risks
Standard-version and platform annotations must stay aligned with trait availability and compiler support.

## Test/Build Signals
- lit directives: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20, c++23; UNSUPPORTED: apple-clang-17
- build signal is compile-time checking through `11` static assertions plus any `ASSERT_SAME_TYPE`/diagnostic expectations.
- runtime signal is a zero-returning `main`; most semantics are checked before execution.
