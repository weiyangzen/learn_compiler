# Research: sources/gcc/libstdc++-v3/testsuite/decimal/operator_neg.cc

## Purpose
- Negative compile test that rejects unsupported operators such as modulus, bitwise operators, and logical operators on decimal objects.

## Important APIs/Data Structures
- Decimal types under test: decimal32, decimal64, decimal128
- Test entry points: modulus, bitwise_right_shift, bitwise_left_shift, bitwise_exclusive_or, bitwise_inclusive_or, logical_and, logical_or, bitwise_complement, logical_not
- Compile-only coverage relies on DejaGnu diagnostics instead of runtime assertions

## Control Flow
- Control flow stops at compilation: the translation unit is accepted only if overload resolution, constraints, and diagnostics match the intended contract.
- Failure is intentional: 83 `dg-error` annotations mark the expressions that must be rejected by the compiler.

## Dependencies
- Direct includes: <decimal/decimal>
- DejaGnu directives: // { dg-do compile }; // { dg-require-effective-target dfp }
- Target dependency: the file only matters on platforms advertising decimal floating-point support through `dfp` or `dfprt`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- This file exercises the `<decimal/decimal>` extension surface and therefore acts as a conformance/regression gate for the libstdc++ decimal TR implementation.

## Risks
- Diagnostic-based tests are brittle if front-end wording or error locations change, even when the underlying semantic rule is still enforced.
- Coverage is target-limited because decimal TR support is not universal; unsupported builders simply skip these tests.

## Test/Build Signals
- Primary harness mode: `compile`.
- Build/target gates: // { dg-do compile }; // { dg-require-effective-target dfp }
- Expected diagnostics: 83 annotated compiler errors.
