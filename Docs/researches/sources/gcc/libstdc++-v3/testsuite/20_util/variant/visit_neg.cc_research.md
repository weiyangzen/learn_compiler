# Research: sources/gcc/libstdc++-v3/testsuite/20_util/variant/visit_neg.cc

## Purpose
This file is a negative compile or debug test for `std::visit` mismatched return-type diagnostics. It intentionally forms ill-formed code or violates a checked precondition so libstdc++ rejects the case instead of silently accepting it.

## Important APIs/data structures
Primary library entry points are `std::variant`, `std::visit`. local scaffolding includes `Visitor`, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
`main` drives the test by calling `test01`. Those helpers build the relevant objects, perform the target operations, and rely on `VERIFY`, `static_assert`, or dg directives to record success.

## Dependencies
Direct header dependencies are `<variant>`, `<testsuite_hooks.h>`. the DejaGnu harness constrains compilation via `// { dg-do compile { target c++20 } }`, `// { dg-error "same return type for all alternatives" "" { target *-*-* } 0 }`, `// { dg-prune-output "in 'constexpr' expansion" }`.

## Integration points
The file plugs into libstdc++'s testsuite as a targeted guard for `std::visit` mismatched return-type diagnostics. It protects the public standard-library API surface rather than any private implementation symbol, so it helps catch regressions caused by template constraints, ABI toggles, debug mode, or new-language-version feature additions.

## Risks
Negative tests are inherently brittle around diagnostics: wording, primary error location, and the exact number of template-instantiation notes can shift when constraints are refactored. The semantic risk they defend against is accidental acceptance of invalid code or missing debug-mode checks.

## Test/build signals
the test is targeted at `C++20`. DejaGnu directives include `// { dg-do compile { target c++20 } }`, `// { dg-error "same return type for all alternatives" "" { target *-*-* } 0 }`, `// { dg-prune-output "in 'constexpr' expansion" }`. there are 1 expected diagnostic markers.
