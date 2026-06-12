# Research: sources/llvm-project/compiler-rt/cmake/builtin-config-ix.cmake

## Purpose
This configuration file determines which compiler-rt builtins libraries can be built for the current platform and toolchain. It probes builtin-specific compiler features, defines all builtin-supported architecture groups, handles Apple platform slices, and decides whether CRT support is available.

## Important APIs/Data Structures
It sets feature variables such as `COMPILER_RT_HAS_FPIC_FLAG`, `COMPILER_RT_HAS_ATOMIC_KEYWORD`, `COMPILER_RT_HAS_ASM_LSE`, `COMPILER_RT_HAS_AARCH64_SME`, `COMPILER_RT_HAS_ARM_UNALIGNED`, and `COMPILER_RT_HAS_ARM_FP`. Architecture sets include `AMDGPU`, `ARM64`, `ARM32`, `NVPTX`, `SPIRV64`, `WASM32`, `WASM64`, `M68K`, `ALL_BUILTIN_SUPPORTED_ARCH`, `BUILTIN_SUPPORTED_ARCH`, and `BUILTIN_SUPPORTED_OS`.

## Control Flow
The file performs compile-only flag/source probes, normalizes `OS_NAME`, defines architecture families, and then splits on Apple versus non-Apple. Apple builds discover SDKs, derive per-platform minimum versions, test builtin architectures for macOS and embedded platforms, and collect supported OS lists. Non-Apple builds optionally run `test_targets` for standalone builtins and filters the all-arch list through available compiler targets.

## Dependencies
It includes `BuiltinTests`, CMake include/source checks, `CompilerRTUtils`, and `CompilerRTDarwinUtils`. On Apple it depends on SDK paths, `SDKSettings.plist`, and `darwin_test_archs`.

## Integration Points
Builtin library CMake files consume `BUILTIN_SUPPORTED_ARCH`, `BUILTIN_SUPPORTED_OS`, and `COMPILER_RT_HAS_<arch>_FLOAT16`. `config-ix.cmake` and top-level compiler-rt options use `COMPILER_RT_HAS_CRT` computed here for Linux and SerenityOS builtins contexts.

## Risks
Apple support is highly SDK-version dependent, especially simulator arm64 and macOS arm64 availability. GPU targets require flags such as `-nogpulib`, `-flto`, and code object options to be detected correctly. Standalone builtins rely on `test_targets` having the right default target triple.

## Test/Build Signals
Configure output includes supported builtin architecture messages for macOS, simulators, embedded platforms, and the final `Builtin supported architectures` line. Feature checks appear as CMake try-compile cache variables.
