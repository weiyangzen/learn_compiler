# Research: sources/llvm-project/libcxx/cmake/config-ix.cmake

## Purpose
Probes compiler, linker, libc, sanitizer, and platform-library capabilities for libc++ configuration.

## Important APIs/Data Structures
- Important visible symbols and knobs include cache/config variables: `LIBCXX_HAS_GCC_S_LIB`, `CMAKE_REQUIRED_FLAGS`, `MINGW_RUNTIME`, `MINGW_LIBRARIES`, `LIBCXX_HAS_PTHREAD_LIB`, `LIBCXX_HAS_RT_LIB`, `LIBCXX_HAS_ATOMIC_LIB`.

## Control Flow
CMake evaluates the file top to bottom: cache variables and helper functions are defined first, then later statements register sources, configure tests, or add subdirectories.

## Dependencies
- Depends on LLVM/runtimes CMake modules and cache variables supplied by the parent build.

## Integration Points
- Integrated into libc++ CMake configuration before source, include, ABI, and test targets are finalized.

## Risks
Main risks are incompatible option combinations, imported-target/header path drift, and configure checks that diverge from the final compile/link environment.

## Test/Build Signals
- Successful CMake configure/build and downstream lit tests that consume this file are the primary signal.
