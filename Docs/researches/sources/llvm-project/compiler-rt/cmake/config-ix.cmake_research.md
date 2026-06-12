# Research: sources/llvm-project/compiler-rt/cmake/config-ix.cmake

## Purpose
This is the main compiler-rt runtime capability matrix. It probes compiler/linker flags and libraries, computes supported architectures and operating systems, maps Apple platform support, and sets `COMPILER_RT_HAS_*` booleans for sanitizers, profiling, XRay, ORC, and related runtime families.

## Important APIs/Data Structures
Important functions/macros include `get_target_flags_for_arch`, `get_target_link_flags_for_arch`, `get_dynamic_link_flags_for_arch`, `get_test_cc_for_arch`, `get_test_cflags_for_apple_platform`, `get_capitalized_apple_platform`, `is_valid_apple_platform`, and `get_xcrun_platform_from_apple_platform`. Key outputs include `COMPILER_RT_SUPPORTED_ARCH`, `SANITIZER_COMMON_SUPPORTED_ARCH`, `ASAN_SUPPORTED_ARCH`, `TSAN_SUPPORTED_ARCH`, `PROFILE_SUPPORTED_ARCH`, `ORC_SUPPORTED_ARCH`, `ALL_SANITIZERS`, `COMPILER_RT_SANITIZERS_TO_BUILD`, and many `COMPILER_RT_HAS_*` feature booleans.

## Control Flow
The file first runs compiler, linker, library, include, and symbol checks. It writes a simple source and runs `test_targets` to populate supported architectures. It then exposes helper functions for per-arch flags and Apple test flags. After including all supported architecture definitions, it branches into Apple-specific SDK/platform handling or generic target filtering, then converts supported architecture lists and OS predicates into final runtime availability booleans.

## Dependencies
It includes `CMakePushCheckState`, `AddLLVM`, compiler flag checks, include/library/symbol checks, `LLVMCheckCompilerLinkerFlag`, `TestBigEndian`, `AllSupportedArchDefs`, and `CompilerRTDarwinUtils` on Apple. It depends on variables initialized by `base-config-ix.cmake` and helpers from `CompilerRTUtils.cmake`.

## Integration Points
Top-level compiler-rt CMake and each runtime subdirectory use this file's `COMPILER_RT_HAS_*` results to decide whether to add libraries and tests. Lit test configuration uses helper functions to derive test compilers and flags.

## Risks
The file is a critical compatibility surface. Platform predicates are easy to regress, especially for Android API levels, Apple simulators, GPU targets, Windows/MSVC symbolization, and sanitizer subsets. The chosen `COMPILER_RT_SANITIZERS_TO_BUILD` list can silently disable otherwise supported runtimes.

## Test/Build Signals
Configure output includes compiler flag checks, linker feature checks, `Compiler-RT supported architectures`, and runtime availability decisions. Build success or skipped targets are downstream signals that `COMPILER_RT_HAS_*` values matched the environment.
