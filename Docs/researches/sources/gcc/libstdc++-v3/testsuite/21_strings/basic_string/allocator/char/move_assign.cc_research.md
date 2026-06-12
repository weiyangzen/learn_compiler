# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/allocator/char/move_assign.cc

## Purpose
This file is a runtime regression test for allocator propagation during `basic_string` move assignment. It executes concrete library operations and uses the testsuite harness to confirm the resulting state, values, or synchronization behavior.

## Important APIs/data structures
Primary library entry points are `std::char_traits`, `std::basic_string`, `std::is_move_assignable`, `std::is_nothrow_move_assignable`, `std::move`. testsuite helpers such as `__gnu_test::propagating_allocator`, `__gnu_test::tracker_allocator_counter`, `__gnu_test::tracker_allocator` provide assertions, type checks, or custom allocators. local scaffolding includes `C`, `traits`, `propagating_allocator`, `tracker_allocator_counter`, `tracker_allocator`, `alloc_type`, `test_type`, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
`main` drives the test by calling `test01`, `test02`, `test03`, `test04`. Those helpers build the relevant objects, perform the target operations, and rely on `VERIFY`, `static_assert`, or dg directives to record success.

## Dependencies
Direct header dependencies are `<string>`, `<testsuite_hooks.h>`, `<testsuite_allocator.h>`. the DejaGnu harness constrains compilation via `// { dg-do run { target c++11 } }`, `// { dg-require-effective-target cxx11_abi }`.

## Integration points
The file plugs into libstdc++'s testsuite as a targeted guard for allocator propagation during `basic_string` move assignment. It protects the public standard-library API surface rather than any private implementation symbol, so it helps catch regressions caused by template constraints, ABI toggles, debug mode, or new-language-version feature additions.

## Risks
Allocator-aware string tests are vulnerable to subtle regressions in propagation rules, small-string optimization branches, and ABI differences between the C++11 and older string models. A change that keeps visible contents correct can still break allocator identity, noexcept traits, or deallocation counts.

## Test/build signals
the test is targeted at `C++11`. DejaGnu directives include `// { dg-do run { target c++11 } }`, `// { dg-require-effective-target cxx11_abi }`. there are 35 explicit `VERIFY` assertions. there are 2 `static_assert` checks.
