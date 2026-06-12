# Research: sources/gcc/libstdc++-v3/testsuite/20_util/enable_if/requirements/typedefs_neg.cc

## Purpose
Validates `std::enable_if` aliases, typedefs, and negative substitution cases. The file is a requirements/traits compliance test rather than a runtime scenario. It is a negative test that expects compilation or substitution failure rather than a successful run.

## Important APIs/Data Structures
Key APIs and macros: `std::enable_if`.

## Control Flow
Named test entry points include `test01`.

## Dependencies
Direct includes: `<type_traits>`, `testsuite_hooks.h`. Testsuite directives: `{ dg-do compile { target c++11 } }`; `{ dg-error "does not name a type" "" { target *-*-* } 30 }`. `testsuite_hooks.h` supplies the `VERIFY` macro used by libstdc++ runtime checks.

## Integration Points
The file integrates directly with `<type_traits>` and the compiler’s template instantiation/substitution machinery. Language-version directives make the test part of the library’s standards-mode compatibility matrix.

## Risks
The main regression risk is diagnostic drift: the implementation might still reject/accept the right program but emit different wording or fail in a different phase.

## Test/Build Signals
Primary build signal comes from DejaGNU directives: `{ dg-do compile { target c++11 } }`; `{ dg-error "does not name a type" "" { target *-*-* } 30 }`. Negative coverage is intentional: the expected outcome is a compile-time failure matching the annotated `dg-error` site.
