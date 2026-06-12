# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCCheckCpuFeatures.cmake

## Purpose
This module detects host/target CPU feature availability for libc optimized implementations.

## Important APIs/Data Structures
It defines `ALL_CPU_FEATURES`, `LIBC_COMPILE_OPTIONS_NATIVE`, `cpu_supports()`, an internal `_intersection()`, and the cache variable `LIBC_CPU_FEATURES`.

## Control Flow
The module chooses feature lists and native compile flags for x86_64 or AArch64, disables native flags for cross-builds, try-compiles one check source per feature, caches the available features, validates user-requested `LIBC_CPU_FEATURES` against availability, and prints the selected set.

## Dependencies
It depends on architecture booleans from `LLVMLibCArchitectures`, `try_compile`, check sources under `cmake/modules/cpu_features`, and libc compile-option variables.

## Integration Points
Benchmark CMake and compile-option rules use `cpu_supports()` and `LIBC_CPU_FEATURES` to select optimized implementations and flags such as FMA, SSE, AVX, SVE, or MOPS.

## Risks
Using `-march=native` or `-mcpu=native` can interact badly with shared compiler caches, as documented in the file. Cross-build detection reuses default compile options instead of probing the running host CPU.

## Test/Build Signals
CMake status output `Set CPU features: ...` and successful feature check compilations are the main signals.
