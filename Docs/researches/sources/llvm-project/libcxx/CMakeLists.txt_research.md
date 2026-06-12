# Research: sources/llvm-project/libcxx/CMakeLists.txt

## Purpose
Top-level libc++ CMake configuration for options, validation, output layout, feature macros, build flags, and subdirectories.

## Important APIs/Data Structures
- Important visible symbols and knobs include functions/helpers: `cxx_add_basic_build_flags`, `cxx_add_exception_flags`, `cxx_add_rtti_flags`, `cxx_add_module_flags`, `get_sanitizer_flags`, `cxx_link_system_libraries`, `cxx_add_windows_flags`, `cxx_add_common_build_flags`; cache/config variables: `LLVM_SUBPROJECT_TITLE`, `LLVM_COMMON_CMAKE_UTILS`, `CMAKE_FOLDER`, `LIBCXX_SOURCE_DIR`, `LIBCXX_BINARY_DIR`, `LIBCXX_TARGETING_CLANG_CL`, `LIBCXX_SUPPORTED_HARDENING_MODES`, `LIBCXX_HARDENING_MODE`; build/test commands: `LIBCXX_ENABLE_SHARED`, `LIBCXX_ENABLE_STATIC`, `LIBCXX_ENABLE_EXCEPTIONS`, `LIBCXX_ENABLE_RTTI`, `LIBCXX_ENABLE_FILESYSTEM`, `LIBCXX_INCLUDE_TESTS`, `LIBCXX_ENABLE_RANDOM_DEVICE`, `LIBCXX_ENABLE_LOCALIZATION`.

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
