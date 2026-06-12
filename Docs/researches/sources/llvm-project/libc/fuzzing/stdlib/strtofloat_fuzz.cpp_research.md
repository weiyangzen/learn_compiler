# Research: sources/llvm-project/libc/fuzzing/stdlib/strtofloat_fuzz.cpp

## Purpose
This fuzzer differentially tests llvm-libc `strtof`, `strtod`, `strtold`, and `atof` parsing against MPFR at the effective precision for each floating type.

## Important APIs/Data Structures
Primary entry point: `LLVMFuzzerTestOneInput`. Local helpers or callable symbols: `LLVMFuzzerTestOneInput`, `effective_precision`. Direct libc/support dependencies include `hdr/math_macros.h`, `src/__support/FPUtil/FPBits.h`, `src/stdlib/atof.h`, `src/stdlib/strtod.h`, `src/stdlib/strtof.h`, `src/stdlib/strtold.h`, `utils/MPFRWrapper/mpfr_inc.h`.

## Control Flow
It copies fuzz bytes into a null-terminated buffer, masks MPFR's base-independent `@` exponent marker, asks MPFR to parse the string, derives the consumed length and effective precision, then compares libc results and end-pointer movement for float, double, and long double.

## Dependencies
Direct includes are `src/stdlib/atof.h`, `src/stdlib/strtod.h`, `src/stdlib/strtof.h`, `src/stdlib/strtold.h`, `src/__support/FPUtil/FPBits.h`, `hdr/math_macros.h`, `stddef.h`, `stdint.h`, `utils/MPFRWrapper/mpfr_inc.h`. The target is intended to be built by llvm-libc fuzzer CMake support with sanitizer/libFuzzer-compatible entry points.

## Integration Points
It sits under `libc/fuzzing` and is consumed by the llvm-libc fuzzer build to exercise implementation code below `src/` without going through application-level tests.

## Risks
The target must handle MPFR base-selection differences, NaN comparison semantics, subnormal precision, and large arbitrary strings. Current coverage is round-to-nearest only.

## Test/Build Signals
Build signals are successful compilation of the fuzzer target and its declared dependencies. Runtime signals are no `__builtin_trap`, sanitizer failure, leak report, or hang across corpus and generated inputs.
