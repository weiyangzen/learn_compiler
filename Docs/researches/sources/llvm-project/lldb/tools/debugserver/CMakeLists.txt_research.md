# Research: sources/llvm-project/lldb/tools/debugserver/CMakeLists.txt

## Purpose

This CMake file is the top-level entry for building LLDB's Darwin `debugserver`. It supports both in-tree and standalone builds, prepares LLDB CMake modules for standalone mode, disables Clang modules in the subtree, and delegates the actual target construction to `source/`.

## Important APIs and Data Structures

- `project(Debugserver LANGUAGES C CXX ASM-ATT)` declares a standalone-capable project.
- `LLDB_BUILT_STANDALONE` marks standalone configuration when the debugserver directory is the CMake source root.
- `CMAKE_MODULE_PATH`, `LLDBStandalone`, `debugserverConfig`, and `AddLLDB` bootstrap LLDB CMake helpers for standalone mode.
- `remove_module_flags()` disables Clang modules for this subtree.
- `add_subdirectory(source)` hands off to the detailed debugserver build.

## Control Flow

CMake declares the project and includes `GNUInstallDirs`. If this directory is the source root, it marks the build standalone, extends the module path to LLVM/LLDB CMake directories, includes LLDB setup modules, sets `LLDB_SOURCE_DIR`, and adds LLDB headers. It then disables module flags because debugserver includes ObjC++ code and finally descends into `source`.

## Dependencies

The file depends on CMake 3.20, LLDB CMake modules, debugserver configuration modules, and the `source` subdirectory. Standalone mode assumes relative paths back to the LLDB and LLVM CMake trees.

## Integration Points

In an LLDB monorepo build, this file is added from `lldb/tools/CMakeLists.txt` on Darwin when a system debugserver is not requested. In standalone mode, it is the root CMake project for building debugserver independently.

## Risks

Relative standalone paths are fragile if the source layout changes. Disabling modules is necessary for ObjC++ compatibility but can hide module-related issues that other LLDB subdirectories see. This file delegates most platform validation to `source/CMakeLists.txt`, so partial configuration errors may appear later.

## Test and Build Signals

Signals include successful configuration both in-tree and standalone, no Clang module flags leaking into debugserver sources, and CMake continuing into the `source` subdirectory where `debugserver` and `lldbDebugserverCommon` are defined.
