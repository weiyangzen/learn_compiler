# Research: sources/llvm-project/clang-tools-extra/clang-change-namespace/tool/CMakeLists.txt

## Purpose

This CMake file builds the standalone `clang-change-namespace` executable and links it to the local `clangChangeNamespace` library plus the Clang and LLVM components needed for AST matching, refactoring, rewriting, formatting, and diagnostics.

## Important APIs/data structures

- `include_directories(${CMAKE_CURRENT_SOURCE_DIR}/..)` exposes the library header to the tool source.
- `set(LLVM_LINK_COMPONENTS FrontendOpenMP Support)` declares LLVM components used by the executable.
- `add_clang_tool(clang-change-namespace ClangChangeNamespace.cpp)` defines the tool target.
- `clang_target_link_libraries()` links Clang libraries such as `clangASTMatchers`, `clangFormat`, `clangFrontend`, `clangRewrite`, and `clangTooling`.
- `target_link_libraries()` links the private `clangChangeNamespace` library.

## Control flow

CMake first adjusts include paths, records LLVM components, creates the executable from `ClangChangeNamespace.cpp`, links required Clang libraries, and then links the local implementation library. The target depends on the parent directory defining `clangChangeNamespace`.

## Dependencies

The file depends on LLVM/Clang CMake helpers including `add_clang_tool` and `clang_target_link_libraries`, the Clang libraries listed in the target, and the local `clangChangeNamespace` target.

## Integration points

This is the build bridge between the command-line driver and `ChangeNamespaceTool`. It integrates the tool with the wider clang-tools-extra build so users can invoke `clang-change-namespace` as a normal Clang tool.

## Risks

Missing or stale link libraries surface as unresolved symbols from AST matchers, formatting, rewriting, YAML output, diagnostics, or tooling. The parent include directory is required for `#include "ChangeNamespace.h"`; removing it would break the tool source unless include paths are otherwise supplied.

## Test/build signals

The primary signal is that the `clang-change-namespace` target configures, builds, and links. Runtime smoke tests should confirm option parsing, AST action execution, replacement formatting, YAML dumping, and in-place overwrite modes.
