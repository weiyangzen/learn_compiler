# Research: sources/llvm-project/libc/fuzzing/stdio/printf_float_conv_fuzz.cpp

## Purpose
This fuzz target stress-tests llvm-libc floating-point `snprintf` conversion for `%f`, `%e`, `%g`, `%a`, and their long-double variants by comparing formatted output against MPFR.

## Important APIs/Data Structures
Primary entry point: `LLVMFuzzerTestOneInput`. Local helpers or callable symbols: `LLVMFuzzerTestOneInput`, `simple_streq`, `simple_strlen`, `test_vals`. Direct libc/support dependencies include `src/__support/FPUtil/FPBits.h`, `src/stdio/snprintf.h`, `utils/MPFRWrapper/mpfr_inc.h`.

## Control Flow
The fuzzer decodes bytes into a double payload, width, precision, and long-double payload, clamps width and precision to `MAX_SIZE`, formats each supported conversion with `LIBC_NAMESPACE::snprintf`, formats the same case with `mpfr_snprintf`, and traps on size or content mismatches.

## Dependencies
Direct includes are `src/stdio/snprintf.h`, `src/__support/FPUtil/FPBits.h`, `stddef.h`, `stdint.h`, `utils/MPFRWrapper/mpfr_inc.h`. The target is intended to be built by llvm-libc fuzzer CMake support with sanitizer/libFuzzer-compatible entry points.

## Integration Points
It sits under `libc/fuzzing` and is consumed by the llvm-libc fuzzer build to exercise implementation code below `src/` without going through application-level tests.

## Risks
The comparison is intentionally strict, so MPFR formatting differences, rounding edge cases, NaNs, infinities, and long-double ABI differences can all surface as traps. Width and precision are capped to avoid runaway allocations.

## Test/Build Signals
Build signals are successful compilation of the fuzzer target and its declared dependencies. Runtime signals are no `__builtin_trap`, sanitizer failure, leak report, or hang across corpus and generated inputs.
