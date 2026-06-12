# Research: sources/llvm-project/libcxxabi/cmake/config-ix.cmake

## Purpose
Performs compiler, linker, runtime-library, and platform capability checks needed to build libc++abi with minimal standard-library dependencies.

## Important APIs/Data Structures
Sets variables such as `LIBCXXABI_HAS_C_LIB`, `LIBCXXABI_HAS_GCC_S_LIB`, `LIBCXXABI_HAS_GCC_LIB`, `CXX_SUPPORTS_NOSTDLIBXX_FLAG`, `C_SUPPORTS_NODEFAULTLIBS_FLAG`, `C_SUPPORTS_COMMENT_LIB_PRAGMA`, `CXX_SUPPORTS_NOSTDINCXX_FLAG`, `LIBCXXABI_HAS_DL_LIB`, `LIBCXXABI_HAS_PTHREAD_LIB`, and `LIBCXXABI_HAS_CXA_THREAD_ATEXIT_IMPL`.

## Control Flow
It checks C/gcc/compiler-rt runtime availability, adjusts `CMAKE_REQUIRED_FLAGS` to mirror `-nostdlib++` or `-nodefaultlibs`, adds required support libraries for check links, disables sanitizers during checks when needed, probes `#pragma comment(lib)`, and performs platform-specific library checks.

## Dependencies
Uses CMake check modules and optionally `HandleCompilerRT`. Platform branches cover Android, Fuchsia, MinGW, and generic Unix.

## Integration Points
Included by the top-level CMake after target flags are set; its results drive source linking and preprocessor definitions.

## Risks
Configuration checks can disagree with final builds if flags are mutated later. MinGW and sanitizer handling are especially sensitive to missing runtime libraries.

## Test/Build Signals
CMake cache variables document feature detection. Missing libraries surface as configure warnings or later link failures.
