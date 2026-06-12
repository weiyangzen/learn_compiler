# Research: sources/gcc/libstdc++-v3/testsuite/20_util/duration/requirements/typedefs_neg2.cc

## Purpose
Exercises `std::chrono::duration` semantics, arithmetic, construction, and literals. The file is a requirements/traits compliance test rather than a runtime scenario. It is a negative test that expects compilation or substitution failure rather than a successful run.

## Important APIs/Data Structures
Key APIs and macros: `std::chrono::duration<rep_type`, `std::ratio`.
Notable local or instantiated types: `std::chrono::duration<rep_type, period_type>`.

## Control Flow
Named test entry points include `test01`.

## Dependencies
Direct includes: `<chrono>`. Testsuite directives: `{ dg-do compile { target c++11 } }`; `{ dg-error "must be a specialization of std::ratio" "" { target *-*-* } 0 }`; `{ dg-prune-output "'num' is not a member of 'int'" }`; `{ dg-prune-output "'den' is not a member of 'int'" }`; `{ dg-prune-output "'int' is not a class, struct, or union type" }`.

## Integration Points
The file connects chrono duration types to arithmetic operators, literals, comparisons, stream formatting, and conversion helpers. Language-version directives make the test part of the library’s standards-mode compatibility matrix.

## Risks
The main regression risk is diagnostic drift: the implementation might still reject/accept the right program but emit different wording or fail in a different phase.

## Test/Build Signals
Primary build signal comes from DejaGNU directives: `{ dg-do compile { target c++11 } }`; `{ dg-error "must be a specialization of std::ratio" "" { target *-*-* } 0 }`; `{ dg-prune-output "'num' is not a member of 'int'" }`; `{ dg-prune-output "'den' is not a member of 'int'" }`; `{ dg-prune-output "'int' is not a class, struct, or union type" }`. Negative coverage is intentional: the expected outcome is a compile-time failure matching the annotated `dg-error` site.
