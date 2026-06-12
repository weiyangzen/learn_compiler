# Research: sources/llvm-project/libc/fuzzing/stdio/CMakeLists.txt

## Purpose
Registers LLVM libc stdio fuzzers.

## Important APIs/data structures
Uses `add_libc_fuzzer` for `printf_parser_fuzz`, `printf_float_conv_fuzz`, and conditionally `printf_fixed_conv_fuzz`.

## Control flow
Parser and floating conversion fuzzers are always declared, with MPFR required for the floating conversion fuzzer. Fixed-point conversion fuzzing is added only when `LIBC_COMPILER_HAS_FIXED_POINT` is true and compiles with `-ffixed-point`.

## Dependencies
Depends on printf parser, `snprintf`, errno for strerror conversion, FP bits, fixed-point bits, MPFR, and compiler fixed-point support.

## Integration points
Included by top-level fuzzing CMake and maps stdio fuzz source files to fuzzer targets.

## Risks
Fixed-point fuzzing is compiler-gated. The CMake dependency list must remain synchronized with source includes or target builds fail.

## Test/build signals
Building stdio fuzz targets in configurations with and without fixed-point support validates conditional registration.
