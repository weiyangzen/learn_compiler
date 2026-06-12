# Research: sources/gcc/libstdc++-v3/testsuite/20_util/variant/run.cc

## Purpose
This file is a runtime regression test for `std::variant` runtime construction, assignment, and exception paths. It executes concrete library operations and uses the testsuite harness to confirm the resulting state, values, or synchronization behavior. It is tagged with `P0608R3`, `P1957R2`.

## Important APIs/data structures
Primary library entry points are `std::move`, `std::in_place_index`, `std::get`, `std::variant`, `std::string`. local scaffolding includes `AlwaysThrow`, `DeletedMoves`, `U`, `Double`, `big_int`, `ConvertibleToBool`, `ThrowingMoveCtorThrowsCopyCtor`, `A`, and 8 more, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
`main` drives the test by calling `default_ctor`, `copy_ctor`, `move_ctor`, `arbitrary_ctor`, `in_place_index_ctor`, `in_place_type_ctor`, `copy_assign`, `move_assign`, `arbitrary_assign`, `dtor`, and 7 more. Those helpers build the relevant objects, perform the target operations, and rely on `VERIFY`, `static_assert`, or dg directives to record success.

## Dependencies
Direct header dependencies are `<variant>`, `<string>`, `<vector>`, `<unordered_set>`, `<ext/throw_allocator.h>`, `<testsuite_hooks.h>`. the DejaGnu harness constrains compilation via `// { dg-do run { target c++17 } }`.

## Integration points
The file plugs into libstdc++'s testsuite as a targeted guard for `std::variant` runtime construction, assignment, and exception paths. It protects the public standard-library API surface rather than any private implementation symbol, so it helps catch regressions caused by template constraints, ABI toggles, debug mode, or new-language-version feature additions.

## Risks
`std::variant` is heavily template-driven, so small changes in constraints, overload resolution, and value-category forwarding can alter observable behavior without obvious compile failures elsewhere. These tests specifically guard against regressions in visitation, rewritten comparisons, feature macros, and valueless/exception-adjacent paths.

## Test/build signals
the test is targeted at `C++17`. DejaGnu directives include `// { dg-do run { target c++17 } }`. there are 129 explicit `VERIFY` assertions. there are 2 `static_assert` checks.
