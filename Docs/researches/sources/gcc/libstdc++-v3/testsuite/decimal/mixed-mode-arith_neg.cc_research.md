# Research: sources/gcc/libstdc++-v3/testsuite/decimal/mixed-mode-arith_neg.cc

## Purpose
- Negative compile test that rejects arithmetic between decimal types and binary floating-point operands, ensuring no implicit bridge exists for mixed arithmetic.

## Important APIs/Data Structures
- Decimal types under test: decimal32, decimal64, decimal128
- Test entry points: bad_add, bad_subtract, bad_multiply, bad_divide, bad_pluseq, bad_minuseq, bad_timeseq, bad_divideeq
- Compile-only coverage relies on DejaGnu diagnostics instead of runtime assertions

## Control Flow
- Control flow stops at compilation: the translation unit is accepted only if overload resolution, constraints, and diagnostics match the intended contract.
- Failure is intentional: 60 `dg-error` annotations mark the expressions that must be rejected by the compiler.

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
- Expected diagnostics: 60 annotated compiler errors.
