# Research: sources/llvm-project/libc/fuzzing/stdio/printf_fixed_conv_fuzz.cpp

## Purpose
Fuzzes LLVM libc fixed-point printf conversions against MPFR formatting.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::snprintf`, fixed-point `FXRep` and `FXBits`, `long accum` and `unsigned long accum` formats, a `TestResult` enum, `simple_streq`, `clamp`, and templated `test_vals`.

## Control flow
The fuzzer builds a raw fixed-point value, precision, and width from input bytes, clamps width and precision to 10000, then tests `%*.*lk` and `%*.*lK`. `test_vals` computes an equivalent `long double`, sizes the output with `snprintf(nullptr, 0, ...)`, formats with LLVM libc and MPFR, and traps on length or string mismatches.

## Dependencies
Depends on LLVM libc `snprintf`, fixed-point macros and helpers, MPFR, compiler fixed-point support, and dynamic allocation with `new[]`.

## Integration points
Registered only when `LIBC_COMPILER_HAS_FIXED_POINT` is true by `fuzzing/stdio/CMakeLists.txt`.

## Risks
The function leaks buffers on early mismatch returns in `test_vals` because deletes occur only on success. Very large clamped widths/precisions can still allocate large buffers.

## Test/build signals
Building with fixed-point support and running the fuzzer validates fixed-point printf formatting against MPFR `%Lf` reference output.
