# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/powidf2_test.c

## Purpose
This file is a compiler-rt builtins unit test for `__powidf2`, the ABI helper that computes a `double` base raised to an `int` exponent. It verifies integer-power behavior for ordinary finite values and for IEEE-754 edge cases where exact sign handling matters, especially signed zero and infinities.

## Important APIs/Data Structures
- `COMPILER_RT_ABI double __powidf2(double a, int b)`: external builtin under test.
- `test__powidf2(double a, int b, double expected)`: local test helper that calls the builtin, compares the numeric result, and separately compares `signbit`.
- `<math.h>` supplies `INFINITY` and `signbit`.
- `INT_MAX` and `INT_MIN` are used through `int_lib.h`/compiler-rt test infrastructure to exercise exponent limits.

## Control Flow
`main` is a linear sequence of `if (test__powidf2(...)) return 1;` checks. The cases first prove exponent-zero behavior, then positive exponent behavior for zero, negative zero, one, positive infinity, and negative infinity. The next block mirrors those categories for negative exponents, then finite powers of `2` and `-2` check regular exponentiation for even, odd, positive, and negative exponents. Any mismatch prints the failing input and returns a nonzero exit status immediately.

## Dependencies
- The lit line builds the source with `%clang_builtins`, links `%librt`, and runs the produced executable.
- `REQUIRES: librt_has_powidf2` gates the test to configurations where the runtime exposes `__powidf2`.
- The file depends on compiler-rt's `int_lib.h` for ABI annotations and integer limit availability.

## Integration Points
This test validates the double-precision member of the `powi` builtin family. It integrates with compiler-rt's unit-test harness through lit substitutions and exercises the runtime implementation linked from `%librt`, not a local implementation.

## Risks
- The comparisons are exact, which is appropriate for the chosen powers but would be fragile for non-exact decimal expectations.
- Correctness depends on preserving the sign of zero; omitting the `signbit` check would miss important ABI-visible failures.
- The test assumes the implementation handles `INT_MIN` without overflowing when negating the exponent.

## Test/Build Signals
The expected signal is a clean compile, link, and zero exit code under lit when `librt_has_powidf2` is available. Failure output includes `error in __powidf2(...)`, with the computed and expected `double` values.
