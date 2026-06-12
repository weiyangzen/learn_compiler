# Research: sources/llvm-project/clang-tools-extra/clang-reorder-fields/CMakeLists.txt

## Purpose
This CMake file builds the `clangReorderFields` library and adds its command-line tool.

## Important APIs and Data Structures
It sets `LLVM_LINK_COMPONENTS`, uses `add_clang_library`, declares generated dependencies, links Clang libraries, and calls `add_subdirectory(tool)`.

## Control Flow
CMake compiles `Designator.cpp` and `ReorderFieldsAction.cpp` into `clangReorderFields`, links AST, ASTMatchers, Basic, Index, Lex, Serialization, and ToolingCore, then builds the tool subdirectory.

## Dependencies
It depends on `FrontendOpenMP`, support, generated driver options, and Clang AST/matcher/lexer/tooling components.

## Integration Points
The library supplies rewrite logic consumed by `clang-reorder-fields/tool/ClangReorderFields.cpp`.

## Risks
The action relies on lexer and matcher functionality; missing those link libraries would break source replacement or AST matching. `clangIndex` is linked even though the visible code primarily uses AST/matcher utilities.

## Test/Build Signals
Successful `clangReorderFields` and `clang-reorder-fields` builds are the main signals. Refactoring tests should validate library behavior independent of CLI output mode.
