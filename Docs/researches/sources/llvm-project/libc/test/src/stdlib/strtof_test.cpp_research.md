# Research: sources/llvm-project/libc/test/src/stdlib/strtof_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/strtof_test.cpp` is the single-precision string-to-floating conversion conformance test for LLVM libc's `strtof`.

## Important APIs/Data Structures
The key API is `LIBC_NAMESPACE::strtof(const char *, char **) -> float`. `LlvmLibcStrToFTest` derives from `ErrnoCheckingTest` and `ForceRoundingModeTest<RoundingMode::Nearest>`, and `run_test` compares exact `FPBits<float>` values, end-pointer length, and errno.

## Control Flow
Control flow is table-driven through many `run_test` calls covering ordinary decimals, out-of-range values, decimal rounding problems, subnormals, long exponents, hexadecimal normal/subnormal rounding, infinities, NaNs, and implementation-defined NaN payload parsing through parenthesized sequences.

## Dependencies
Dependencies are `FPUtil/FPBits`, `src/stdlib/strtof.h`, `ErrnoCheckingTest`, `FPMatcher`, `RoundingModeUtils`, `Test.h`, and `<stddef.h>`. CMake links errno, `strtof`, and fenv support through `add_fp_unittest`.

## Integration Points
It integrates the public `strtof` API with the shared parser and exact IEEE-754 single-precision rounding behavior.

## Risks
Risks include very strict bit-level expectations and nearest-rounding assumptions. NaN payload behavior is implementation-defined, so these tests also document LLVM libc's chosen payload parsing.

## Test/Build Signals
Build signal: target compiles with fenv and FP matcher support. Test signal: exact float bits, end offsets, and `ERANGE` outcomes match the decimal, hexadecimal, Inf, and NaN matrices.
