# Research: sources/gcc/libstdc++-v3/testsuite/20_util/weak_ptr/comparison/cmp_neg.cc

## Purpose
This file is a negative compile or debug test for removed `std::weak_ptr` relational comparisons. It intentionally forms ill-formed code or violates a checked precondition so libstdc++ rejects the case instead of silently accepting it.

## Important APIs/data structures
Primary library entry points are `std::weak_ptr`. local scaffolding includes `A`, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
`main` drives the test by calling `test01`. Those helpers build the relevant objects, perform the target operations, and rely on `VERIFY`, `static_assert`, or dg directives to record success.

## Dependencies
Direct header dependencies are `<memory>`. the DejaGnu harness constrains compilation via `// { dg-do compile { target c++11 } }`, `// { dg-require-effective-target hosted }`, `p1 < p1; // { dg-error "no match" }`.

## Integration points
The file plugs into libstdc++'s testsuite as a targeted guard for removed `std::weak_ptr` relational comparisons. It protects the public standard-library API surface rather than any private implementation symbol, so it helps catch regressions caused by template constraints, ABI toggles, debug mode, or new-language-version feature additions.

## Risks
Negative tests are inherently brittle around diagnostics: wording, primary error location, and the exact number of template-instantiation notes can shift when constraints are refactored. The semantic risk they defend against is accidental acceptance of invalid code or missing debug-mode checks.

## Test/build signals
the test is targeted at `C++11`. DejaGnu directives include `// { dg-do compile { target c++11 } }`, `// { dg-require-effective-target hosted }`, `p1 < p1; // { dg-error "no match" }`. there are 1 expected diagnostic markers.
