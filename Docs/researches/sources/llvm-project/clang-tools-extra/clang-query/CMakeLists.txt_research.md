# Research: sources/llvm-project/clang-tools-extra/clang-query/CMakeLists.txt

## Purpose
This CMake file builds the `clangQuery` support library and adds the `clang-query` tool subdirectory.

## Important APIs and Data Structures
It sets `LLVM_LINK_COMPONENTS`, uses `add_clang_library`, `clang_target_link_libraries`, and `add_subdirectory(tool)`.

## Control Flow
CMake builds `clangQuery` from `Query.cpp` and `QueryParser.cpp`, declares generated dependencies, links AST, ASTMatchers, Basic, DynamicASTMatchers, Frontend, and Serialization, then descends into the tool directory.

## Dependencies
It depends on LLVM line editor/support components, `FrontendOpenMP`, generated driver options, and Clang dynamic matcher libraries.

## Integration Points
The library is consumed by the standalone `clang-query` executable and encapsulates command parsing/session execution separate from CLI setup.

## Risks
The parser relies on `clangDynamicASTMatchers`; missing that link breaks matcher expression parsing. Line editor support is required for interactive completion through the tool target.

## Test/Build Signals
Successful builds of `clangQuery` and `clang-query` indicate link coverage. Tests should run command parsing and matcher execution in both library and tool contexts.
