# Research: sources/gcc/libstdc++-v3/testsuite/20_util/copyable_function/incomplete_neg.cc

## Purpose
Validates `std::copyable_function` construction, invocation, conversion, and move/copy semantics. It is a negative test that expects compilation or substitution failure rather than a successful run.

## Important APIs/Data Structures
Key APIs and macros: `std::copyable_function<int`.
Notable local or instantiated types: `IncompleteClass`, `Enum`, `std::copyable_function<int(IncompleteClass)>`, `std::copyable_function<int(int, IncompleteClass)>`, `std::copyable_function<int(Enum)>`.

## Control Flow
The file has no substantial runtime helper functions and instead relies on namespace-scope declarations or assertions.

## Dependencies
Direct includes: `<functional>`. Testsuite directives: `{ dg-do compile { target c++26 } }`; `{ dg-error "static assertion failed" "" { target *-*-* } 0 }`.

## Integration Points
The file integrates the new wrapper with callable objects, qualifier matching, feature macros, and construction constraints in `<functional>`. Language-version directives make the test part of the library’s standards-mode compatibility matrix.

## Risks
The main regression risk is diagnostic drift: the implementation might still reject/accept the right program but emit different wording or fail in a different phase.

## Test/Build Signals
Primary build signal comes from DejaGNU directives: `{ dg-do compile { target c++26 } }`; `{ dg-error "static assertion failed" "" { target *-*-* } 0 }`. Negative coverage is intentional: the expected outcome is a compile-time failure matching the annotated `dg-error` site.
