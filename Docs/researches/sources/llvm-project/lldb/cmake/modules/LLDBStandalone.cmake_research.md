# Research: sources/llvm-project/lldb/cmake/modules/LLDBStandalone.cmake

## Purpose
Configures LLDB when built standalone against external LLVM and Clang CMake packages.

## Important APIs/Data Structures
- Finds LLVM and Clang packages, sets LLVM source/include/binary paths, lit path, tablegen executable, output directories, and module paths.
- Function `append_configuration_directories` expands multi-config build directory candidates.
- Defines test support setup and external Clang resource directory handling.

## Control Flow
The module finds LLVM/Clang, initializes cache paths and lit defaults, locates `llvm-lit` and `llvm-tblgen` or native tablegen for cross-compiles, sets runtime/library output dirs, imports LLVM CMake modules, applies LLVM definitions/options, includes source/build include dirs, optionally adds gtest/testing support, enables IDE folders, and validates external Clang resource headers when needed.

## Dependencies
Depends on installed or build-tree LLVM and Clang CMake packages, LLVM CMake modules, TableGen, AddLLVM, HandleLLVMOptions, CheckAtomic, and distribution support.

## Integration Points
Included by top-level LLDB CMake only when LLDB is the root project. It provides the LLVM/Clang build context that in-tree builds inherit automatically.

## Risks
Cross-compiling needs a native LLVM build for tablegen. External Clang resource headers must exist and match the Clang package. Multi-config path expansion must find tools in the correct configuration.

## Test/Build Signals
Signals include successful `find_package(LLVM/Clang)`, located lit/tablegen executables, valid output directories, and successful standalone generation of LLDB targets/tests.
