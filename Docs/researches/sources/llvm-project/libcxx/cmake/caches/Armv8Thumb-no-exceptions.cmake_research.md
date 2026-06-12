# Research: sources/llvm-project/libcxx/cmake/caches/Armv8Thumb-no-exceptions.cmake

## Purpose
Provides the `Armv8Thumb-no-exceptions` libc++ CMake cache preset, setting `CMAKE_CXX_COMPILER_TARGET`, `CMAKE_CXX_FLAGS`, `CMAKE_C_COMPILER_TARGET`, `CMAKE_C_FLAGS` for that platform, sanitizer, language mode, or feature profile.

## Important APIs/Data Structures
- Important visible symbols and knobs include cache/config variables: `CMAKE_CXX_COMPILER_TARGET`, `CMAKE_CXX_FLAGS`, `CMAKE_C_COMPILER_TARGET`, `CMAKE_C_FLAGS`, `LIBCXX_ENABLE_EXCEPTIONS`, `LIBCXXABI_ENABLE_EXCEPTIONS`, `LIBCXX_TEST_PARAMS`, `LIBCXXABI_TEST_PARAMS`.
- The file is a CMake initial-cache preset; the cache variables are the API consumed by later configure logic.

## Control Flow
CMake evaluates the file top to bottom: cache variables and helper functions are defined first, then later statements register sources, configure tests, or add subdirectories.

## Dependencies
- Depends on CMake cache semantics and on top-level libc++/libc++abi/libunwind options that consume these variables.

## Integration Points
- Integrated as an initial CMake cache preset for libc++ CI or platform/runtime build configurations.

## Risks
Main risks are cache-variable interactions with top-level libc++ validation and platform assumptions that only fail later during configure, build, or lit execution.

## Test/Build Signals
- A successful CMake configure with this cache plus relevant libc++/libc++abi/libunwind lit tests is the primary signal.
