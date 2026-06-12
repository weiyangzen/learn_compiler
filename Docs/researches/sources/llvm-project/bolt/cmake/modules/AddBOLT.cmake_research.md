# Research: sources/llvm-project/bolt/cmake/modules/AddBOLT.cmake

## Purpose
This local CMake module defines helper macros used by BOLT subdirectories to create executables, tools, install targets, symlinks, and export metadata in a way that follows LLVM CMake conventions.

## Important APIs/Data Structures
The module exposes three macros: `add_bolt_executable`, `add_bolt_tool`, and `add_bolt_tool_symlink`. It imports `GNUInstallDirs` and `LLVMDistributionSupport`, and relies on LLVM helper APIs including `add_llvm_executable`, `get_target_export_arg`, `add_llvm_install_targets`, `llvm_add_tool_symlink`, and `llvm_install_symlink`.

## Control Flow
`add_bolt_executable` forwards directly to `add_llvm_executable`. `add_bolt_tool` conditionally marks tools `EXCLUDE_FROM_ALL` when `BOLT_BUILD_TOOLS` is off, creates the executable, and, when tool building is enabled, installs it to `${CMAKE_INSTALL_BINDIR}`, creates an `install-<name>` target outside IDE builds, and appends the tool to the global `BOLT_EXPORTS` property. `add_bolt_tool_symlink` always generates build-time and install-time symlinks.

## Dependencies
The macros depend on `BOLT_BUILD_TOOLS`, `LLVM_ENABLE_IDE`, the LLVM distribution support layer, and install directory variables from `GNUInstallDirs`. They assume callers have already configured LLVM's CMake modules.

## Integration Points
BOLT tool CMake files should use these macros rather than raw `add_executable` so install behavior, component naming (`bolt`), target exports, and optional tool exclusion stay consistent. The `BOLT_EXPORTS` global property contributes to distribution/export handling.

## Risks
If `BOLT_BUILD_TOOLS` is false, tool targets may still be generated but excluded from the default build, which can surprise scripts expecting binaries after a plain build. Symlinks are always generated, so callers must ensure destination tools exist in the intended configurations. Install behavior depends on LLVM helper macros, not plain CMake semantics.

## Test/Build Signals
Correct behavior appears as generated BOLT executable targets, optional `install-<tool>` targets, installed binaries under the runtime bindir, and symlinks registered for both build and install. CMake configure failures would usually indicate missing LLVM CMake support or incorrect macro call arguments.
