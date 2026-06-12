# Research: sources/llvm-project/libc/fuzzing/string/CMakeLists.txt

## Purpose
This CMake file declares fuzz targets for llvm-libc string and memory routines.

## Important APIs/Data Structures
Important CMake entry points and targets include `strcmp_fuzz`, `strcpy_fuzz`, `strstr_fuzz`, `memcmp_fuzz`, `bcmp_fuzz`, `strlen_fuzz`, `strnlen_s_differential_fuzz`.

## Control Flow
Each `add_libc_fuzzer` block maps one fuzzer source to the implementation libraries it exercises, such as `strcmp`, `strcpy`, `strstr`, `memcmp`, `bcmp`, `strlen`, and `strnlen_s`.

## Dependencies
Referenced llvm-libc dependency targets include `libc.src.string.memcmp`, `libc.src.string.memcpy`, `libc.src.string.strcmp`, `libc.src.string.strcpy`, `libc.src.string.strlen`, `libc.src.string.strnlen_s`, `libc.src.string.strstr`, `libc.src.strings.bcmp`.

## Integration Points
This file is part of llvm-libc's build graph; downstream generated headers or fuzzer executables depend on the targets declared here.

## Risks
Because each target links directly to selected implementation components, stale dependencies can hide coverage gaps or fail only under sanitizer/fuzzer builds.

## Test/Build Signals
CMake configure success, target generation, and successful builds of the named header/fuzzer targets are the primary signals. For fuzzer files, successful sanitizer/libFuzzer linkage is also significant.
