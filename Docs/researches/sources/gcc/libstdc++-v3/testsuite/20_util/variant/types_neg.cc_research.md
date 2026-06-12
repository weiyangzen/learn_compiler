# Research: sources/gcc/libstdc++-v3/testsuite/20_util/variant/types_neg.cc

## Purpose
This file is a negative compile or debug test for ill-formed `std::variant` alternative lists. It intentionally forms ill-formed code or violates a checked precondition so libstdc++ rejects the case instead of silently accepting it.

## Important APIs/data structures
Primary library entry points are `std::variant`.

## Control flow
Most of the checking happens during translation through 1 `static_assert` expressions, preprocessor guards, or expected diagnostics. Named functions present locally are none.

## Dependencies
Direct header dependencies are `<variant>`. the DejaGnu harness constrains compilation via `// { dg-do compile { target c++17 } }`, `std::variant<> v0; // { dg-error "here" }`, `// { dg-error "must have at least one alternative" "" { target *-*-* } 0 }`, `std::variant<int, void> v1; // { dg-error "here" }`, `std::variant<int, const void> v2; // { dg-error "here" }`, `std::variant<int, int&> v3; // { dg-error "here" }`, and 5 more.

## Integration points
The file plugs into libstdc++'s testsuite as a targeted guard for ill-formed `std::variant` alternative lists. It protects the public standard-library API surface rather than any private implementation symbol, so it helps catch regressions caused by template constraints, ABI toggles, debug mode, or new-language-version feature additions.

## Risks
Negative tests are inherently brittle around diagnostics: wording, primary error location, and the exact number of template-instantiation notes can shift when constraints are refactored. The semantic risk they defend against is accidental acceptance of invalid code or missing debug-mode checks.

## Test/build signals
the test is targeted at `C++17`. DejaGnu directives include `// { dg-do compile { target c++17 } }`, `std::variant<> v0; // { dg-error "here" }`, `// { dg-error "must have at least one alternative" "" { target *-*-* } 0 }`, `std::variant<int, void> v1; // { dg-error "here" }`, `std::variant<int, const void> v2; // { dg-error "here" }`, `std::variant<int, int&> v3; // { dg-error "here" }`, `std::variant<int, void()> v4; // { dg-error "here" }`, `std::variant<int, int[]> v5; // { dg-error "here" }`, and 3 more. there are 1 `static_assert` checks. there are 9 expected diagnostic markers.
