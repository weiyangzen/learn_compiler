# Research: sources/gcc/libstdc++-v3/testsuite/20_util/declval/requirements/1_neg.cc

## Purpose
Verifies `std::declval` availability and misuse diagnostics. The file is a requirements/traits compliance test rather than a runtime scenario. It is a negative test that expects compilation or substitution failure rather than a successful run.

## Important APIs/Data Structures
Key APIs and macros: `std::declval<int>`.

## Control Flow
Named test entry points include `test01`.

## Dependencies
Direct includes: `<utility>`. Testsuite directives: `{ dg-do compile { target c++11 } }`; `{ dg-error "declval.. must not be used" "" { target *-*-* } 0 }`.

## Integration Points
The file integrates directly with `<type_traits>` and the compiler’s template instantiation/substitution machinery. Language-version directives make the test part of the library’s standards-mode compatibility matrix.

## Risks
The main regression risk is diagnostic drift: the implementation might still reject/accept the right program but emit different wording or fail in a different phase.

## Test/Build Signals
Primary build signal comes from DejaGNU directives: `{ dg-do compile { target c++11 } }`; `{ dg-error "declval.. must not be used" "" { target *-*-* } 0 }`. Negative coverage is intentional: the expected outcome is a compile-time failure matching the annotated `dg-error` site.
