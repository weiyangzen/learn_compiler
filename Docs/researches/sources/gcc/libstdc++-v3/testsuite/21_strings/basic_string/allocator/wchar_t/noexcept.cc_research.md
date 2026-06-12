# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/allocator/wchar_t/noexcept.cc

## Purpose
This file is a compile-time conformance test for `basic_string` allocator-dependent noexcept traits. It primarily relies on successful translation, feature macros, `static_assert`, or signature checks rather than rich runtime behavior.

## Important APIs/data structures
Primary library entry points are `std::char_traits`, `std::allocator`, `std::basic_string`, `std::move`. testsuite helpers such as `__gnu_test::propagating_allocator` provide assertions, type checks, or custom allocators. local scaffolding includes `C`, `traits`, `propagating_allocator`, `alloc_type`, `test_type`, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
Most of the checking happens during translation through 6 `static_assert` expressions, preprocessor guards, or expected diagnostics. Named functions present locally are `test01`, `test02`, `test03`.

## Dependencies
Direct header dependencies are `<string>`, `<testsuite_allocator.h>`. the DejaGnu harness constrains compilation via `// { dg-do compile { target c++11 } }`, `// { dg-require-effective-target cxx11_abi }`.

## Integration points
This test extends the same `basic_string` coverage used for narrow characters into the `wchar_t` specialization. That matters because libstdc++ shares algorithms between the specializations but still has character-type-specific ABI and trait interactions.

## Risks
Allocator-aware string tests are vulnerable to subtle regressions in propagation rules, small-string optimization branches, and ABI differences between the C++11 and older string models. A change that keeps visible contents correct can still break allocator identity, noexcept traits, or deallocation counts.

## Test/build signals
the test is targeted at `C++11`. DejaGnu directives include `// { dg-do compile { target c++11 } }`, `// { dg-require-effective-target cxx11_abi }`. there are 6 `static_assert` checks.
