# Research: sources/llvm-project/lld/cmake/modules/AddLLD.cmake

## Purpose
Provides LLD-specific CMake macros for defining libraries, executables, tools, and symlinks with LLVM install/export behavior.

## Important APIs/Data Structures
`add_lld_library`, `add_lld_executable`, `add_lld_tool`, and `add_lld_symlink` are the main macros. They wrap LLVM helpers, manage install targets, PDB installation, distribution exports, generated-driver object mode, and global `LLD_ALL_LIBS`/`LLD_EXPORTS` properties.

## Control Flow
Callers invoke these macros from backend and tool CMake files. The macros parse arguments, choose normal executable generation or llvm-driver integration, install targets when appropriate, and append exports for package configuration.

## Dependencies
Depends on LLVM CMake modules `GNUInstallDirs` and `LLVMDistributionSupport`, plus LLVM helper macros such as `llvm_add_library`, `add_llvm_executable`, `generate_llvm_objects`, and symlink installers.

## Integration Points
All LLD component libraries and tools integrate through these macros, so they bridge per-directory build definitions into installable LLVM/LLD distributions.

## Risks
Incorrect export/install logic affects downstream consumers and package builds. Generated-driver conditional paths must stay aligned with LLVM driver tool lists and distribution component filtering.

## Test/Build Signals
Build-system signal comes from configuring and building LLD with normal, standalone, distribution, and llvm-driver modes. Install target generation validates the export paths.
