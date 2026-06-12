# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/allocator/wchar_t/copy_assign.cc

## Purpose
This file is a runtime regression test for allocator propagation during `basic_string` copy assignment. It executes concrete library operations and uses the testsuite harness to confirm the resulting state, values, or synchronization behavior. It is tagged with `PR libstdc++/79254`, `libstdc++/79254`, `LWG2579`.

## Important APIs/data structures
Primary library entry points are `std::char_traits`, `std::basic_string`. testsuite helpers such as `__gnu_test::propagating_allocator` provide assertions, type checks, or custom allocators. local scaffolding includes `C`, `traits`, `propagating_allocator`, `alloc_type`, `test_type`, `throw_alloc`, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
`main` drives the test by calling `test01`, `test02`, `test03`, `test04`, `test05`. Those helpers build the relevant objects, perform the target operations, and rely on `VERIFY`, `static_assert`, or dg directives to record success.

## Dependencies
Direct header dependencies are `<string>`, `<testsuite_hooks.h>`, `<testsuite_allocator.h>`, `<ext/throw_allocator.h>`. the DejaGnu harness constrains compilation via `// { dg-do run { target c++11 } }`, `// { dg-require-effective-target cxx11_abi }`.

## Integration points
This test extends the same `basic_string` coverage used for narrow characters into the `wchar_t` specialization. That matters because libstdc++ shares algorithms between the specializations but still has character-type-specific ABI and trait interactions.

## Risks
Allocator-aware string tests are vulnerable to subtle regressions in propagation rules, small-string optimization branches, and ABI differences between the C++11 and older string models. A change that keeps visible contents correct can still break allocator identity, noexcept traits, or deallocation counts.

## Test/build signals
the test is targeted at `C++11`. DejaGnu directives include `// { dg-do run { target c++11 } }`, `// { dg-require-effective-target cxx11_abi }`. there are 25 explicit `VERIFY` assertions.
