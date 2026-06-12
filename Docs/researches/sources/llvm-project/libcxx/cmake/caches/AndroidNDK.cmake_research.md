# Research: sources/llvm-project/libcxx/cmake/caches/AndroidNDK.cmake

## Purpose
Provides the `AndroidNDK` libc++ CMake cache preset, setting `LIBCXX_SHARED_OUTPUT_NAME`, `LIBCXX_STATIC_OUTPUT_NAME`, `LIBCXX_ABI_VERSION`, `LIBCXX_ABI_NAMESPACE` for that platform, sanitizer, language mode, or feature profile.

## Important APIs/Data Structures
- Important visible symbols and knobs include cache/config variables: `LIBCXX_SHARED_OUTPUT_NAME`, `LIBCXX_STATIC_OUTPUT_NAME`, `LIBCXX_ABI_VERSION`, `LIBCXX_ABI_NAMESPACE`, `LIBCXX_ENABLE_ABI_LINKER_SCRIPT`, `LIBCXX_STATICALLY_LINK_ABI_IN_SHARED_LIBRARY`, `LIBCXXABI_ENABLE_SHARED`, `LIBCXXABI_USE_LLVM_UNWINDER`.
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
