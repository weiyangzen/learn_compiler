# Research: sources/gcc/libstdc++-v3/testsuite/20_util/default_delete/void_neg.cc

## Purpose
Checks `std::default_delete` construction and negative deletion cases. It is a negative test that expects compilation or substitution failure rather than a successful run.

## Important APIs/Data Structures
Key APIs and macros: `std::default_delete<void>`.

## Control Flow
Named test entry points include `test01`.

## Dependencies
Direct includes: `<memory>`. Testsuite directives: `{ dg-do compile { target c++11 } }`; `{ dg-error "delete pointer to incomplete type" "" { target *-*-* } 0 }`; `{ dg-prune-output "invalid application of 'sizeof' to a void type" }`; `{ dg-prune-output {deleting 'void\*' is undefined} }`.

## Integration Points
The file sits at the boundary between smart-pointer support code and the type system rules for deletable pointer forms. Language-version directives make the test part of the library’s standards-mode compatibility matrix.

## Risks
The main regression risk is diagnostic drift: the implementation might still reject/accept the right program but emit different wording or fail in a different phase.

## Test/Build Signals
Primary build signal comes from DejaGNU directives: `{ dg-do compile { target c++11 } }`; `{ dg-error "delete pointer to incomplete type" "" { target *-*-* } 0 }`; `{ dg-prune-output "invalid application of 'sizeof' to a void type" }`; `{ dg-prune-output {deleting 'void\*' is undefined} }`. Negative coverage is intentional: the expected outcome is a compile-time failure matching the annotated `dg-error` site.
