# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/cons/char/nullptr.cc

## Purpose
This file is a negative compile or debug test for `basic_string` handling of null pointer constructor inputs. It intentionally forms ill-formed code or violates a checked precondition so libstdc++ rejects the case instead of silently accepting it. It is tagged with `P2166R1`.

## Important APIs/data structures
Primary library entry points are `std::string`, `std::nullptr_t`, `std::is_same_v`, `std::allocator`, `std::string_view`. local scaffolding includes `S`, `J`, which is used to force specific overload, allocator, ownership, or exception paths.

## Control flow
The translation unit defines `nullptr_t`, `requires` and the checks are concentrated inside those helpers or at namespace scope.

## Dependencies
Direct header dependencies are `<string>`. the DejaGnu harness constrains compilation via `// { dg-do compile { target c++11 } }`, `std::string s = nullptr; // { dg-error "deleted" "P2166R1" { target c++23 } }`, `std::string s2{ S{} }; // { dg-error "deleted" "PR 104099" { target c++23 } }`, `std::string s3{ J{} }; // { dg-error "ambiguous" "PR 104099" { target c++23 } }`.

## Integration points
The file plugs into libstdc++'s testsuite as a targeted guard for `basic_string` handling of null pointer constructor inputs. It protects the public standard-library API surface rather than any private implementation symbol, so it helps catch regressions caused by template constraints, ABI toggles, debug mode, or new-language-version feature additions.

## Risks
Negative tests are inherently brittle around diagnostics: wording, primary error location, and the exact number of template-instantiation notes can shift when constraints are refactored. The semantic risk they defend against is accidental acceptance of invalid code or missing debug-mode checks.

## Test/build signals
the test is targeted at `C++11`. DejaGnu directives include `// { dg-do compile { target c++11 } }`, `std::string s = nullptr; // { dg-error "deleted" "P2166R1" { target c++23 } }`, `std::string s2{ S{} }; // { dg-error "deleted" "PR 104099" { target c++23 } }`, `std::string s3{ J{} }; // { dg-error "ambiguous" "PR 104099" { target c++23 } }`. there are 3 expected diagnostic markers.
