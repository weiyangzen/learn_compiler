# Research: sources/llvm-project/libc/test/src/stdlib/strtod_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/strtod_test.cpp` is the double-precision string-to-floating conversion conformance test for LLVM libc's `strtod`.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::strtod(const char *, char **) -> double`. `LlvmLibcStrToDTest` combines `ErrnoCheckingTest` with `ForceRoundingModeTest<RoundingMode::Nearest>`, and `run_test` compares exact `FPBits<double>` storage plus end-pointer offsets and expected errno.

## Control Flow
Tests cover simple decimal and hexadecimal inputs, Eisel-Lemire fallback cases, known historical failures, overflow and underflow, very long decimal/exponent strings, fuzz-discovered malformed inputs, exponent-marker edge cases, and a documented rounding disagreement with older glibc behavior.

## Dependencies
Dependencies are `FPUtil/FPBits`, `src/stdlib/strtod.h`, `ErrnoCheckingTest`, `ErrnoSetterMatcher`, `RoundingModeUtils`, `Test.h`, and `<stddef.h>`. CMake links errno, `strtod`, and fenv support through `add_fp_unittest`.

## Integration Points
It integrates the public `strtod` API with LLVM libc's decimal/hex parser, rounding-mode controls, and errno reporting.

## Risks
Risks include exact bit expectations that are intentionally strict and nearest-rounding-specific. The file is large because parser bugs often appear only in long or adversarial strings; future changes should preserve end-pointer assertions as well as value assertions.

## Test/Build Signals
Build signal: the floating-point unit-test target compiles with fenv support. Test signal: exact double bit patterns, `str_end` offsets, and `ERANGE` behavior match the curated cases.
