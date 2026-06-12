# Research: sources/llvm-project/libc/test/src/__support/FPUtil/CMakeLists.txt

## Purpose
Registers tests for floating-point utility support components.

## Important APIs/data structures
Uses `add_custom_target(libc-fputil-tests)`, `add_fp_unittest`, and `add_libc_test` for dyadic float, FP bits, rounding mode, bfloat16, and comparison operations.

## Control flow
Always registers core FP utility tests, returns early in full builds before currently disabled bfloat16-related tests, and uses MPFR for tests that need reference math.

## Dependencies
Depends on FPUtil targets such as dyadic_float, fp_bits, fpbits_str, rounding_mode, bfloat16, comparison_operations, integer literals, sign, and type-property macros.

## Integration points
Connects reusable floating-point primitives to the common FP test helper and MPFR-backed validation path.

## Risks
MPFR availability and full-build gating affect coverage; comments note a temporary bfloat16 disablement condition.

## Test/build signals
Successful configuration creates `libc-fputil-tests` and eligible FP utility targets with correct MPFR dependencies.
