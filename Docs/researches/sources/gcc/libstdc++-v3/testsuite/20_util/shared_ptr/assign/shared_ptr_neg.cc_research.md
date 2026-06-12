# Research: sources/gcc/libstdc++-v3/testsuite/20_util/shared_ptr/assign/shared_ptr_neg.cc

## Purpose
Exercises assignment semantics for `std::shared_ptr`, with `shared_ptr_neg` targeting one conversion or ownership-transfer path.
This is a negative compilation coverage; The file is expected to fail compilation for an ill-formed use, and the embedded `dg-error` annotations define the failure surface the library must preserve.

## Important APIs/Data Structures
- Primary library surface: `std::shared_ptr`.
- Public headers under test: `<memory>`, `<testsuite_hooks.h>`.
- Local helper types: `A`, `B`.
- Test entry points/helpers: `test01()`.

## Control Flow
- The translation unit relies on compile-time checking inside `test01()` or namespace-scope assertions.
- Negative expectations are encoded with `dg-error` markers, so a successful test means compilation fails for the intended reason.

## Dependencies
- Standard library dependencies: `<memory>`.
- GCC testsuite scaffolding: `<testsuite_hooks.h>`.
- Harness directives influence the build with `hosted`.

## Integration Points
- This case sits in the smart-pointer test matrix, so it complements constructor, assignment, cast, comparison, and atomic coverage for the same facility.

## Risks
- Diagnostic text can be brittle across compiler changes; the test intentionally prunes some output, but wording-sensitive failures remain a maintenance risk.
- Many cases encode historical DRs and regression numbers, so small implementation refactors can silently reopen previously fixed ownership or overload-resolution bugs.

## Test/Build Signals
- Harness mode: `compile { target c++11 `.
- Language mode signal: `c++11`.
- Passing means the compiler rejects the program in the expected place; a clean compile would indicate a regression in constraints or diagnostics.
