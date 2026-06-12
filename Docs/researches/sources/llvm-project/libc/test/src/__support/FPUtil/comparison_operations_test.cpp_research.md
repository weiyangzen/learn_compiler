# Research: sources/llvm-project/libc/test/src/__support/FPUtil/comparison_operations_test.cpp

## Purpose
This file verifies libc floating-point comparison helpers: `equals`, `less_than`, `greater_than`, `less_than_or_equals`, and `greater_than_or_equals`. It focuses on IEEE comparison semantics, signed zero equivalence, infinities, finite ordering, quiet NaN behavior, signaling NaN behavior, and floating-point exception flags.

## Important APIs/Data Structures
The test fixture template `ComparisonOperationsTest<T>` derives from `FEnvSafeTest` and uses `DECLARE_SPECIAL_CONSTANTS(T)` for zeros, infinities, quiet NaNs, and signaling NaNs. The tested API surface is in `src/__support/FPUtil/comparison_operations.h`; exception state is checked with `clear_except` and `EXPECT_FP_EXCEPTION`.

## Control Flow
Each fixture method tests one relation. Normal finite cases and infinities are asserted first, then lambdas exercise quiet NaNs and signaling NaNs while clearing and checking `FE_INVALID`. The `TEST_COMPARISON_OPS` macro instantiates the methods for `float`, `double`, `long double`, optional `float16`, optional `float128`, and `BFloat16`.

## Dependencies
The file depends on `bfloat16.h`, comparison operations, type property macros, `FEnvSafeTest`, FP matchers, and the unit test framework. It also relies on `FE_ALL_EXCEPT` and `FE_INVALID` availability through the libc floating-point environment support.

## Integration Points
These comparisons are low-level utilities used by libc math and support code where direct compiler comparisons may not expose the desired exception behavior. The type matrix ties the helper functions to all configured libc floating types, including extension and bfloat16 support.

## Risks
Expected NaN exception behavior differs by ordered relation: equality with quiet NaN expects no exception, while ordered comparisons with quiet NaN expect `FE_INVALID`. Platform FEnv behavior or disabled floating exception support could make the tests fragile. The tests do not inspect NaN payload propagation, only boolean result and exception state.

## Test/Build Signals
Passing indicates comparison helpers preserve core IEEE semantics and exception behavior across configured floating types. Build-time optional sections signal whether `float16` and `float128` are enabled in the target configuration.
