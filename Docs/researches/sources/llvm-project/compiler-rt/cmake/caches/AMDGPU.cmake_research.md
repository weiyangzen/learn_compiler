# Research: sources/llvm-project/compiler-rt/cmake/caches/AMDGPU.cmake

## Purpose
This CMake cache preset configures compiler-rt for AMDGPU-oriented runtime builds. It narrows the build to the default target and enables the pieces useful for GPU compiler-rt support.

## Important APIs/Data Structures
The file sets cache variables only. Important toggles include `COMPILER_RT_DEFAULT_TARGET_ONLY=ON`, `COMPILER_RT_BUILD_BUILTINS=ON`, `COMPILER_RT_BAREMETAL_BUILD=ON`, `COMPILER_RT_BUILD_SANITIZERS=ON`, `COMPILER_RT_SANITIZERS_TO_BUILD=ubsan_minimal`, `COMPILER_RT_BUILD_PROFILE=ON`, and `COMPILER_RT_PROFILE_BAREMETAL=ON`.

## Control Flow
There is no conditional flow. CMake loads the cache entries before configure, and later config files interpret them when selecting target architecture, runtime components, and sanitizer subsets.

## Dependencies
This preset depends on the user providing an AMDGPU-compatible compiler target through the surrounding CMake invocation. It relies on `construct_compiler_rt_default_triple` and config probes to recognize GPU builds and flags.

## Integration Points
It feeds `base-config-ix.cmake`, `builtin-config-ix.cmake`, and `config-ix.cmake` by disabling unrelated runtimes and selecting `ubsan_minimal` plus profiling for baremetal GPU output.

## Risks
Because `COMPILER_RT_DEFAULT_TARGET_ONLY` is on, `CMAKE_C_COMPILER_TARGET` must be set appropriately. Enabling sanitizer builds but limiting them to `ubsan_minimal` means other sanitizer expectations in tests or packaging would be wrong.

## Test/Build Signals
Expected configure signals include GPU/default-target detection and supported architecture lists containing the AMDGPU architecture. Build output should focus on builtins, minimal UBSan, and profile runtime artifacts.
