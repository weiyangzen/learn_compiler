# Research: sources/llvm-project/cmake/Modules/GNUInstallPackageDir.cmake

## Purpose
This module provides LLVM's package CMake install directory variable, mirroring `GNUInstallDirs` behavior for installed CMake package subdirectories.

## Important APIs/data structures
- Cache variable: `CMAKE_INSTALL_PACKAGEDIR`, defaulting to `lib${LLVM_LIBDIR_SUFFIX}/cmake`.
- Internal macros: `_GNUInstallPackageDir_cache_convert_to_path` and `_GNUInstallPackageDir_cache_path`.
- Uses CMake cache type/helpstring manipulation.

## Control flow
- `_GNUInstallPackageDir_cache_path` creates the cache path variable if undefined.
- `_GNUInstallPackageDir_cache_convert_to_path` converts an uninitialized `-D` cache entry into a `PATH` cache entry while preserving the user value converted to CMake path syntax.
- The module initializes `CMAKE_INSTALL_PACKAGEDIR` at load time.

## Dependencies
- Depends on `LLVM_LIBDIR_SUFFIX` for multi-lib install layouts.
- Vendors simplified behavior from CMake's `GNUInstallDirs` internals to avoid depending on unstable private implementation details.

## Integration points
- Used by LLVM projects installing `LLVMConfig.cmake`, project config files, and other CMake package metadata.
- Provides a consistent package-directory cache variable parallel to standard install-dir variables.

## Risks
- Cache variable conversion is subtle; changing type handling can affect command-line `-D` behavior.
- The module handles only the simplified cases LLVM needs, not all GNUInstallDirs behavior.
- Typo in the leading comment is harmless but indicates this is a small vendored utility.

## Test/build signals
- Configure signal: `CMAKE_INSTALL_PACKAGEDIR` appears as a `PATH` cache entry with the expected default/help text.
- Install signal: CMake package files are installed under the configured package directory.
