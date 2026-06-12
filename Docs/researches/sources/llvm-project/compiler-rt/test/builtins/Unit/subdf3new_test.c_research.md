# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/subdf3new_test.c

## Purpose
This file is a lit-driven compiler-rt unit test for the `__subdf3` double-precision software subtraction builtin. It validates IEEE-754 double subtraction across a broad set of exact bit-pattern inputs, including zeros, subnormals, normal finite values, infinities, cancellation boundaries, rounding-sensitive cases, and NaN behavior. The test is enabled only when the lit feature `librt_has_subdf3` is present.

## Important APIs/Data Structures
The primary external API is `COMPILER_RT_ABI double __subdf3(double a, double b)`, documented in the file as returning `a - b`. The local helper `test__subdf3(uint64_t a_rep, uint64_t b_rep, uint64_t expected_rep, int line)` converts integer representations to doubles with `fromRep64`, calls the builtin, and compares results with either `compareResultD` or exact `toRep64` equality. `fp_test.h` supplies representation conversion and floating comparison helpers. `int_lib.h` supplies compiler-rt ABI/type definitions. The macro wrapper injects `__LINE__` for diagnostics.

## Control Flow
`main` initializes an aggregate `status` and ORs in every test result. Each case passes raw 64-bit encodings rather than decimal literals, so control flow is a linear table of precise subtraction expectations. Generic builds accept any NaN when the expected encoding is the canonical quiet NaN; `COMPILER_RT_ARM_OPTIMIZED_FP` defines `EXPECT_EXACT_RESULTS` and `ARM_NAN_HANDLING`, switching comparison to exact representation equality and enabling an extra Arm-specific NaN propagation table.

## Dependencies
The test depends on `%clang_builtins`, `%librt`, `%run`, `int_lib.h`, `fp_test.h`, `<inttypes.h>`, and `<stdio.h>`. The behavior being exercised is provided by the linked compiler-rt builtins runtime, not by the host C operator.

## Integration Points
This file integrates with LLVM lit through `RUN: %clang_builtins %s %librt -o %t && %run %t` and with compiler-rt builtin feature discovery through `REQUIRES: librt_has_subdf3`. It is also sensitive to the Arm optimized floating-point implementation because that implementation promises stricter NaN payload behavior than the generic comparison path requires.

## Risks
The table is large and hand-maintained, so risk is concentrated in expected bit encodings and in assumptions about NaN canonicalization. The exact-result Arm path can expose target-specific differences that the generic path intentionally tolerates. Because failures report the source line, preserving the line macro wrapper matters for debugging.

## Test/Build Signals
A successful run returns `0`; any mismatch prints the input encodings, actual result encoding, expected encoding, and line number before returning nonzero. The lit feature gate prevents execution when `__subdf3` is unavailable in the built runtime.
