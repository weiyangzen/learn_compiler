# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/c.limits/cfloat.pass.cpp

## purpose
- Verifies that `<cfloat>` exposes the required floating-point limit macros, including standard-version-gated subnormal and decimal digit macros.

## important APIs/data structures
- Header under test: `<cfloat>`.
- Required macros checked: `DBL_DECIMAL_DIG`, `DBL_DIG`, `DBL_EPSILON`, `DBL_HAS_SUBNORM`, `DBL_MANT_DIG`, `DBL_MAX`, `DBL_MAX_10_EXP`, `DBL_MAX_EXP`, `DBL_MIN`, `DBL_MIN_10_EXP`, `DBL_MIN_EXP`, `DBL_TRUE_MIN`, `DECIMAL_DIG`, `FLT_DECIMAL_DIG`, `FLT_DIG`, `FLT_EPSILON`, `FLT_EVAL_METHOD`, `FLT_HAS_SUBNORM`, and 22 more.

## control flow
- `main` immediately returns success; this is a compile/run placeholder with no internal branching.

## dependencies
- Direct dependencies are `<cfloat>`, `"test_macros.h"`.
- Uses libc++ `test_macros.h` for dialect, ABI, feature, exception, or platform guards.
- Lit/test directives: none.

## integration points
- Integrates as a language-support conformance node in the libc++ lit test tree.

## risks
- The placeholder shape catches build integration regressions but not behavioral regressions.

## test/build signals
- Expected signal is compile/run success with 0 `static_assert` checks and 0 runtime assertions.
- Preprocessor `#error` checks make missing or incorrectly valued macros hard compile failures.
