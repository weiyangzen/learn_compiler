# Research: sources/gcc/libstdc++-v3/testsuite/20_util/reference_wrapper/ref_neg.cc

## Purpose
Provides compile { target c++11  coverage for std::reference_wrapper in the `ref_neg` test case.
This is a negative compilation coverage; The file is expected to fail compilation for an ill-formed use, and the embedded `dg-error` annotations define the failure surface the library must preserve.

## Important APIs/Data Structures
- Primary library surface: `std::reference_wrapper`.
- Public headers under test: `<functional>`.
- Local helper types: `X`.
- Test entry points/helpers: `test01()`.

## Control Flow
- `main()` dispatches to `test01()`.
- Negative expectations are encoded with `dg-error` markers, so a successful test means compilation fails for the intended reason.

## Dependencies
- Standard library dependencies: `<functional>`.

## Integration Points
- This case plugs into the broader `reference_wrapper` matrix that covers construction, invocation, deduction, common-reference behavior, and diagnostics.

## Risks
- Diagnostic text can be brittle across compiler changes; the test intentionally prunes some output, but wording-sensitive failures remain a maintenance risk.

## Test/Build Signals
- Harness mode: `compile { target c++11 `.
- Language mode signal: `c++11`.
- Passing means the compiler rejects the program in the expected place; a clean compile would indicate a regression in constraints or diagnostics.
