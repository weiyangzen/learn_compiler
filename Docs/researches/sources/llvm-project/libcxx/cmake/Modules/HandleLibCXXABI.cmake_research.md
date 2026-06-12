# Research: sources/llvm-project/libcxx/cmake/Modules/HandleLibCXXABI.cmake

## Purpose
Creates imported/interface CMake targets for the selected C++ ABI library used by libc++.

## Important APIs/Data Structures
- Important visible symbols and knobs include functions/helpers: `import_private_headers`, `import_static_library`, `import_shared_library`; cache/config variables: `found`, `src`, `dst`, `LIBCXX_CXX_ABI_INCLUDE_PATHS`.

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
