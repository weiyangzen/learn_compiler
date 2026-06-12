# Research: sources/llvm-project/compiler-rt/cmake/caches/NVPTX.cmake

## Purpose
This cache preset configures compiler-rt for NVPTX default-target builds. It enables builtins and baremetal profile support while disabling sanitizer and host-oriented runtimes.

## Important APIs/Data Structures
Key cache entries include `COMPILER_RT_DEFAULT_TARGET_ONLY=ON`, `COMPILER_RT_BUILD_BUILTINS=ON`, `COMPILER_RT_BAREMETAL_BUILD=ON`, `COMPILER_RT_BUILD_SANITIZERS=OFF`, `COMPILER_RT_BUILD_PROFILE=ON`, and `COMPILER_RT_PROFILE_BAREMETAL=ON`. XRay, libFuzzer, MemProf, ORC, GWP-ASan, and Scudo-with-LLVM-libc are disabled.

## Control Flow
The file has no logic beyond setting cache values. Later configuration code interprets those values when probing `nvptx64` and GPU-specific compile flags.

## Dependencies
It depends on a compiler capable of targeting NVPTX and on a matching `CMAKE_C_COMPILER_TARGET`. GPU probing in `CompilerRTUtils.cmake` adds compile-only requirements such as `-flto -c` for non-AMDGPU GPU targets.

## Integration Points
The preset narrows `builtin-config-ix.cmake` and `config-ix.cmake` decisions toward builtins/profile artifacts for NVPTX, avoiding sanitizer builds.

## Risks
Tests are enabled, but cross-running GPU tests requires a loader or emulator setup. Default-target-only mode will fatal if the compiler target is not supplied consistently.

## Test/Build Signals
Configure should detect a GPU build and supported `nvptx64` architecture. Runtime output should be limited to builtins and baremetal profile libraries.
