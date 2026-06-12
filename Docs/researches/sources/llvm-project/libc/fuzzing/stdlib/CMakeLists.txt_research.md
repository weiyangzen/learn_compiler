# Research: sources/llvm-project/libc/fuzzing/stdlib/CMakeLists.txt

## Purpose
This CMake file declares the stdlib fuzzer targets for sorting and string-to-number conversion coverage.

## Important APIs/Data Structures
Important CMake entry points and targets include `quick_sort_fuzz`, `heap_sort_fuzz`, `atof_differential_fuzz`, `strtofloat_fuzz`, `strtointeger_differential_fuzz`, `strtointeger_differential_fuzz_cleaner`, `strtointeger_fuzz`.

## Control Flow
Configuration calls `add_libc_fuzzer` for each target, attaches source files and helper headers, and records implementation dependencies. `strtointeger_differential_fuzz_cleaner` is a second build of the same source with `LIBC_COPT_FUZZ_ATOI_CLEANER_INPUT` enabled.

## Dependencies
Referenced llvm-libc dependency targets include `libc.hdr.math_macros`, `libc.src.__support.FPUtil.fp_bits`, `libc.src.stdlib.atof`, `libc.src.stdlib.atoi`, `libc.src.stdlib.atol`, `libc.src.stdlib.atoll`, `libc.src.stdlib.qsort_util`, `libc.src.stdlib.strtod`, `libc.src.stdlib.strtof`, `libc.src.stdlib.strtol`, `libc.src.stdlib.strtold`, `libc.src.stdlib.strtoll`.

## Integration Points
This file is part of llvm-libc's build graph; downstream generated headers or fuzzer executables depend on the targets declared here.

## Risks
Incorrect dependency names or missing `NEED_MPFR` gating can produce link failures or fuzzers that run without required reference libraries.

## Test/Build Signals
CMake configure success, target generation, and successful builds of the named header/fuzzer targets are the primary signals. For fuzzer files, successful sanitizer/libFuzzer linkage is also significant.
