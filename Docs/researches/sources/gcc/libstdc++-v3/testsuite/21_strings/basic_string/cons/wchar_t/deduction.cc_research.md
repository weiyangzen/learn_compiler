# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/cons/wchar_t/deduction.cc

## Purpose
This file is a compile-time conformance test for `basic_string` class template argument deduction. It primarily relies on successful translation, feature macros, `static_assert`, or signature checks rather than rich runtime behavior. It is tagged with `LWG 3075`, `LWG 3076`.

## Important APIs/data structures
Primary library entry points are `std::wstring`, `std::allocator`, `std::basic_string`, `std::move`, `std::wstring_view`. local scaffolding includes `require_same`, `__gnu_test`, `std`, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
The translation unit defines `check_type`, `test01`, `test02`, `test05`, `test06` and the checks are concentrated inside those helpers or at namespace scope.

## Dependencies
Direct header dependencies are `<string>`, `<testsuite_iterators.h>`. the DejaGnu harness constrains compilation via `// { dg-do compile { target c++17 } }`.

## Integration points
This test extends the same `basic_string` coverage used for narrow characters into the `wchar_t` specialization. That matters because libstdc++ shares algorithms between the specializations but still has character-type-specific ABI and trait interactions.

## Risks
`basic_string` combines allocator policy, iterator validity, null-termination invariants, and multiple ABI paths. Many of these tests cover regressions where content comparisons alone would miss allocator state, checked-iterator behavior, or exception-safety failures.

## Test/build signals
the test is targeted at `C++17`. DejaGnu directives include `// { dg-do compile { target c++17 } }`.
