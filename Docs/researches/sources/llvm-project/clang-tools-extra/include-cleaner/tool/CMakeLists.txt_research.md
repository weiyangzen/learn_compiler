# Research: sources/llvm-project/clang-tools-extra/include-cleaner/tool/CMakeLists.txt

## Purpose
Builds the standalone `clang-include-cleaner` command-line tool.

## Important APIs/data structures
Uses `set(LLVM_LINK_COMPONENTS)`, `include_directories("../lib")`, `add_clang_tool`, `DISABLE_PCH_REUSE`, `clang_target_link_libraries`, and `target_link_libraries`.

## Control flow
CMake exposes internal library headers to the tool, compiles `IncludeCleaner.cpp`, links required clang libraries, and links the `clangIncludeCleaner` implementation library.

## Dependencies
Depends on `IncludeCleaner.cpp`, `clangIncludeCleaner`, and clang Basic/Frontend/Lex/Format/Serialization/Tooling libraries.

## Integration points
Produces the user-facing CLI exercised by include-cleaner lit tests.

## Risks
The tool includes private `../lib` headers, so internal API changes can break the CLI. PCH reuse is disabled due to an incomplete template-instantiation issue.

## Test/build signals
Successful `clang-include-cleaner` build and lit CLI tests validate this file.
