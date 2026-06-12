# Research: sources/llvm-project/clang-tools-extra/clang-move/CMakeLists.txt

## Purpose
This CMake file builds the `clangMove` library and includes the `clang-move` tool subdirectory.

## Important APIs and Data Structures
It sets `LLVM_LINK_COMPONENTS`, uses `add_clang_library` for `Move.cpp` and `HelperDeclRefGraph.cpp`, declares dependencies, and links required Clang libraries.

## Control Flow
CMake configures support/OpenMP components, creates a static library target, links analysis/AST/matcher/basic/format/frontend/lex/serialization/tooling libraries, and then adds the `tool` subdirectory.

## Dependencies
It depends on generated `omp_gen` and `ClangDriverOptions`, plus Clang analysis and tooling components.

## Integration Points
The `clangMove` library provides reusable move logic consumed by `clang-move/tool/ClangMove.cpp`.

## Risks
The library has broad Clang dependencies; removing one can break matcher, rewrite, or helper-graph functionality. Tool subdirectory inclusion is required to build the user executable.

## Test/Build Signals
Successful target builds for `clangMove` and downstream `clang-move` are the main signals. Link tests should exercise both helper graph and rewrite paths.
