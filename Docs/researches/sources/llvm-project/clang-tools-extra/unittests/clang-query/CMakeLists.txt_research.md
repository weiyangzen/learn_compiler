# Research: sources/llvm-project/clang-tools-extra/unittests/clang-query/CMakeLists.txt

## Purpose

This CMake file declares the clang-query unit test target for parser and query execution tests.

## Important APIs and Data Structures

- `LLVM_LINK_COMPONENTS` includes `FrontendOpenMP` and `Support`.
- `include_directories` adds the production `clang-query` source directory.
- `add_extra_unittest(ClangQueryTests QueryEngineTest.cpp QueryParserTest.cpp)` declares the test executable.
- `clang_target_link_libraries` links AST, ASTMatchers, Basic, DynamicASTMatchers, Frontend, Serialization, and Tooling.
- `target_link_libraries` links the `clangQuery` production library.

## Control Flow

CMake sets components, exposes clang-query headers, declares the unittest target, and attaches Clang and clang-query libraries.

## Dependencies

The target depends on Clang AST matcher infrastructure, dynamic matcher parsing, ASTUnit/tooling support, and the `clangQuery` library.

## Integration Points

This file binds `QueryEngineTest.cpp` and `QueryParserTest.cpp` into one executable, ensuring parser-level and execution-level clang-query behavior are tested together.

## Risks

Changes to dynamic matcher or query library dependencies may require updates to the explicit link list. Header movement in production clang-query sources would require include path changes.

## Test and Build Signals

Successful build creates `ClangQueryTests`. Link failures indicate missing Clang AST matcher, tooling, or `clangQuery` dependencies.
