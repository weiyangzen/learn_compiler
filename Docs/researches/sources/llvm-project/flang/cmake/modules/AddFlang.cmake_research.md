# Research: sources/llvm-project/flang/cmake/modules/AddFlang.cmake

## Purpose
This CMake module defines Flang-specific wrappers around LLVM build helpers for libraries, executables, tools, subdirectories, symlinks, installation, exports, IDE organization, and Windows version resources.

## Important APIs/data structures
The module provides `set_flang_windows_version_resource_properties`, `add_flang_subdirectory`, `add_flang_library`, `add_flang_executable`, `add_flang_tool`, and `add_flang_symlink`. `add_flang_library` parses options `SHARED`, `STATIC`, and `INSTALL_WITH_TOOLCHAIN`, plus multi-value groups `ADDITIONAL_HEADERS`, `CLANG_LIBS`, `MLIR_LIBS`, and `MLIR_DEPS`.

## Control flow
`add_flang_library` optionally gathers public headers for IDE generators, chooses library type from parsed options, calls `llvm_add_library`, links requested Clang and MLIR libraries, adds MLIR dependencies in monorepo builds, installs eligible targets, appends global `FLANG_LIBS` and `FLANG_EXPORTS`, assigns a compile job pool, and sets target folder/resource properties. Tool and executable macros wrap LLVM helpers and conditionally install tools when `FLANG_BUILD_TOOLS` is enabled.

## Dependencies
The module includes `GNUInstallDirs` and `LLVMDistributionSupport`. It relies on LLVM CMake functions such as `llvm_add_library`, `add_llvm_subdirectory`, `add_llvm_executable`, `add_llvm_install_targets`, `llvm_add_tool_symlink`, `llvm_install_symlink`, and export helper `get_target_export_arg`, plus Clang/MLIR target-link helpers.

## Integration points
This module is consumed by Flang `CMakeLists.txt` files to declare libraries and tools consistently. It centralizes install behavior, export tracking, target folder assignment, toolchain-only exceptions, and Flang compile job-pool throttling.

## Risks
Incorrect option parsing or install conditions can omit libraries from exports or install sets. The static/shared selection deliberately prioritizes explicit `STATIC` over `BUILD_SHARED_LIBS` for some runtime libraries. Header globbing is IDE-only, so source organization changes may affect developer projects without changing command-line builds.

## Test/build signals
Build configuration should create real targets when sources are available or phony targets otherwise, populate `FLANG_LIBS`/`FLANG_EXPORTS`, and generate install targets outside IDE mode. Failures usually appear as missing linked Clang/MLIR dependencies, bad install components, or export target mismatches.
