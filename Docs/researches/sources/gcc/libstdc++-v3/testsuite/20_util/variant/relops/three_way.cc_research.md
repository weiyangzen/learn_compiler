# Research: sources/gcc/libstdc++-v3/testsuite/20_util/variant/relops/three_way.cc

## Purpose
This file is a compile-time conformance test for `std::variant` three-way and relational comparisons. It primarily relies on successful translation, feature macros, `static_assert`, or signature checks rather than rich runtime behavior.

## Important APIs/data structures
Primary library entry points are `std::variant`, `std::in_place_index`, `std::is_eq`, `std::is_lt`, `std::is_gt`, `std::monostate`. local scaffolding includes `V`, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
Most of the checking happens during translation through 16 `static_assert` expressions, preprocessor guards, or expected diagnostics. Named functions present locally are `test01`, `test02`.

## Dependencies
Direct header dependencies are `<variant>`. the DejaGnu harness constrains compilation via `// { dg-do compile { target c++20 } }`.

## Integration points
The file plugs into libstdc++'s testsuite as a targeted guard for `std::variant` three-way and relational comparisons. It protects the public standard-library API surface rather than any private implementation symbol, so it helps catch regressions caused by template constraints, ABI toggles, debug mode, or new-language-version feature additions.

## Risks
`std::variant` is heavily template-driven, so small changes in constraints, overload resolution, and value-category forwarding can alter observable behavior without obvious compile failures elsewhere. These tests specifically guard against regressions in visitation, rewritten comparisons, feature macros, and valueless/exception-adjacent paths.

## Test/build signals
the test is targeted at `C++20`. DejaGnu directives include `// { dg-do compile { target c++20 } }`. there are 16 `static_assert` checks.
