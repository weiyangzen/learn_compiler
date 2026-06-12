# Research: sources/llvm-project/flang/lib/FrontendTool/CMakeLists.txt

## Purpose
This CMake file defines the `flangFrontendTool` library target. The target packages the frontend-tool entry point that executes a configured compiler invocation and connects it to the frontend, pass pipelines, LLVM plugin support, MLIR pass support, and Clang driver option libraries.

## Important APIs/Data Structures
The key build API is `add_flang_library(flangFrontendTool ...)`. It compiles `ExecuteCompilerInvocation.cpp`, declares a generated-target dependency on `flangFrontend`, links Flang libraries `flangFrontend` and `flangPasses`, LLVM components `Option`, `Plugins`, and `Support`, MLIR library `MLIRPass`, and Clang libraries `clangBasic`, `clangOptions`, and `clangDriver`.

## Control Flow
CMake creates the library from the single source file, ensures the transitive MLIR dependencies of `flangFrontend` are generated before building this target, then links the required Flang/LLVM/MLIR/Clang components. There is no runtime control flow in this file, but the link composition determines which APIs are available to `ExecuteCompilerInvocation.cpp`.

## Dependencies
Build-time dependencies are Flang frontend and pass libraries, LLVM option/plugin/support components, MLIR pass infrastructure, and Clang basic/options/driver libraries. The explicit `DEPENDS flangFrontend` entry exists to order generated MLIR dependencies.

## Integration Points
The target is consumed by the Flang driver/frontend executable code that needs `executeCompilerInvocation()`. Its link libraries must satisfy plugin loading, option table access, MLIR command-line pass registration, and frontend action construction used in `ExecuteCompilerInvocation.cpp`.

## Risks
Missing or stale link components can surface as unresolved symbols only in certain build configurations, especially around plugin loading, Clang option tables, or MLIR pass manager command-line registration. The manual dependency note indicates generated MLIR dependency ordering is important. Adding code to `ExecuteCompilerInvocation.cpp` may require updating this file with new LLVM, MLIR, Clang, or Flang libraries.

## Test/Build Signals
Build signals are the primary validation: successful `flangFrontendTool` compilation/linking, generated MLIR dependency ordering, and executable linkage that uses this library. CMake or link tests should catch missing `LINK_COMPONENTS`, `MLIR_LIBS`, or `CLANG_LIBS` when the frontend tool gains new dependencies.
