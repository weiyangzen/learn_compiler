# Research: sources/gcc/libstdc++-v3/testsuite/experimental/array/neg.cc

## Purpose
- Negative compile test that ensures `make_array` does not silently deduce an unintended reference-wrapper-based element type without an explicit target.

## Important APIs/Data Structures
- Primary API: `std::experimental::make_array`
- Reference-wrapper input: `std::ref` is used to force deduction and cv/ref edge cases
- Compile-time test functions: main

## Control Flow
- Control flow stops at compilation: the translation unit is accepted only if overload resolution, constraints, and diagnostics match the intended contract.
- Failure is intentional: 1 `dg-error` annotations mark the expressions that must be rejected by the compiler.

## Dependencies
- Direct includes: <experimental/array>, <functional>
- DejaGnu directives: // { dg-do compile { target c++14 } }; // { dg-error "explicit target type" "" { target *-*-* } 0 }

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The file specifically validates the deduction and constraint behavior of `make_array`, which feeds into user-facing convenience construction patterns.

## Risks
- Diagnostic-based tests are brittle if front-end wording or error locations change, even when the underlying semantic rule is still enforced.

## Test/Build Signals
- Primary harness mode: `compile`.
- Build/target gates: // { dg-do compile { target c++14 } }; // { dg-error "explicit target type" "" { target *-*-* } 0 }
- Expected diagnostics: 1 annotated compiler errors.
