# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/capacity/char/resize_and_overwrite.cc

## Purpose
This file is a runtime regression test for `basic_string::resize_and_overwrite` callback and storage rules. It executes concrete library operations and uses the testsuite harness to confirm the resulting state, values, or synchronization behavior. It is tagged with `LWG 3645`, `P1072R10`.

## Important APIs/data structures
Primary library entry points are `std::string`, `std::strncmp`, `std::strcpy`, `std::move`, `std::memset`, `std::char_traits`. local scaffolding includes `Op`, `size_type`, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
`main` drives the test by calling `test01`, `test02`, `test03`, `test04`, `test05`, `test06`, `test07`. Those helpers build the relevant objects, perform the target operations, and rely on `VERIFY`, `static_assert`, or dg directives to record success.

## Dependencies
Direct header dependencies are `<string>`, `<cstring>`, `<testsuite_hooks.h>`. the DejaGnu harness constrains compilation via `// { dg-do run { target c++23 } }`, `// { dg-add-options no_pch }`.

## Integration points
The file plugs into libstdc++'s testsuite as a targeted guard for `basic_string::resize_and_overwrite` callback and storage rules. It protects the public standard-library API surface rather than any private implementation symbol, so it helps catch regressions caused by template constraints, ABI toggles, debug mode, or new-language-version feature additions.

## Risks
The main risk area is storage invariants: callback forwarding, permitted writes through `p`, null termination at `p[n]`, exception cleanup, and constexpr behavior can all break under small implementation refactors. The extension wrapper also risks drifting away from the primary test if the macro-renamed entry point changes behavior.

## Test/build signals
the test is targeted at `C++23`. DejaGnu directives include `// { dg-do run { target c++23 } }`, `// { dg-add-options no_pch }`. there are 36 explicit `VERIFY` assertions. there are 1 `static_assert` checks.
